# System Flow   
## 1. Data Crawling
Only Chrome version 92 and previous gachon subject Search version is supported.    
Crawl year, semester, subject etc from gachon university homepage.    
You should change the path of chromedriver to your own on the first line of the code.

    driver = webdriver.Chrome('C:/Users/USer/chromedriver_win32/chromedriver.exe')
    driver.get('http://sg.gachon.ac.kr/main?attribute=timeTable&gbn=P&lang=ko%27%27')
    driver.maximize_window()

    select = Select(driver.find_element_by_id('year'))
    select.select_by_value('2020')
    select = Select(driver.find_element_by_id('hakgi'))
    select.select_by_value('20')
    select = Select(driver.find_element_by_id('p_isu_cd'))
    select.select_by_value('1')

    ddelement = Select(driver.find_element_by_id('p_univ_cd'))
    ddelement.select_by_visible_text('IT융합대학')
    ddelement = Select(driver.find_element_by_id('p_maj_cd'))
    ddelement.select_by_visible_text('AI·소프트웨어학부(소프트웨어전공)')
    button = driver.find_element_by_css_selector('button').click()

    GU_dict = {'outline':[],
               'goal' : []
                }

    for i in range(0,999):
        plan = driver.find_elements_by_css_selector('.xi-paper')[i].click()
        driver.switch_to_window(driver.window_handles[-1])
        table = driver.find_elements_by_class_name('tbl-view')[2]
        tbody = table.find_element_by_tag_name("tbody")
        rows = tbody.find_element_by_tag_name("tr")
        body= rows.find_element_by_tag_name("td")
        GU_dict['outline'].append(body.text)
        table = driver.find_elements_by_class_name('tbl-view')[3]
        tbody = table.find_element_by_tag_name("tbody")
        rows = tbody.find_element_by_tag_name("tr")
        body= rows.find_element_by_tag_name("td")
        GU_dict['goal'].append(body.text)
        driver.close()
        driver.switch_to.window(driver.window_handles[0])

    test = pd.DataFrame.from_dict(GU_dict)
    test.tail()

## 2. Hybrid Filtering
### - Predict grade
I referred to the SKT recommendation system education lecture materials.   
Each professor's rating was predicted using MatrixFactorization with the ratings of students who took each professor before.

    class MatrixFactorization():
        def __init__(self, R, k, learning_rate, reg_param, epochs, verbose=False):
            self._R = R
            self._num_users, self._num_items = R.shape
            self._k = k
            self._learning_rate = learning_rate
            self._reg_param = reg_param
            self._epochs = epochs
            self._verbose = verbose

        def fit(self):
            self._P = np.random.normal(size=(self._num_users, self._k))
            self._Q = np.random.normal(size=(self._num_items, self._k))
            self._b_P = np.zeros(self._num_users)
            self._b_Q = np.zeros(self._num_items)
            self._b = np.mean(self._R[np.where(self._R != 0)])
            self._training_process = []
            for epoch in range(self._epochs):
                xi, yi = self._R.nonzero()
                for i, j in zip(xi, yi):
                    self.gradient_descent(i, j, self._R[i, j])
                cost = self.cost()
                self._training_process.append((epoch, cost))
            if self._verbose == True and ((epoch + 1) % 10 == 0):
                print("Iteration: %d ; cost = %.4f" % (epoch + 1, cost))

        def cost(self):
            xi, yi = self._R.nonzero()
            cost = 0
            for x, y in zip(xi, yi):
                cost += pow(self._R[x, y] - self.get_prediction(x, y), 2)
            return np.sqrt(cost / len(xi))

        def gradient(self, error, i, j):
            dp = (error * self._Q[j, :]) - (self._reg_param * self._P[i, :])
            dq = (error * self._P[i, :]) - (self._reg_param * self._Q[j, :])
            return dp, dq

        def gradient_descent(self, i, j, rating):
            prediction = self.get_prediction(i, j)
            error = rating - prediction
            self._b_P[i] += self._learning_rate * (error - self._reg_param * self._b_P[i])
            self._b_Q[j] += self._learning_rate * (error - self._reg_param * self._b_Q[j])
            dp, dq = self.gradient(error, i, j)
            self._P[i, :] += self._learning_rate * dp
            self._Q[j, :] += self._learning_rate * dq

        def get_prediction(self, i, j):
            return self._b + self._b_P[i] + self._b_Q[j] + self._P[i, :].dot(self._Q[j, :].T)

        def get_complete_matrix(self):
            return self._b + self._b_P[:, np.newaxis] + self._b_Q[np.newaxis:, ] + self._P.dot(self._Q.T)

     factorizer = MatrixFactorization(R, k=3, learning_rate=0.01, reg_param=0.01, epochs=1000, verbose=False)
     factorizer.fit()
     result = factorizer.get_complete_matrix()

### - Find Associations
We find a correlation by applying FP-growth to data applied with MatrixFactorization and Stochastic gradient descent.     
A person who gives 40 points to a particular professor discovers the same characteristics as another particular professor giving 20 points.

    sgd_np = sgd_df.to_numpy()
    te = TransactionEncoder()
    te_ary = te.fit(sgd_np).transform(sgd_np)
    df = pd.DataFrame(te_ary, columns=te.columns_)
    fp = fpgrowth(df, min_support=0.2, use_colnames=True)
    result_fp = pd.DataFrame(fp)

### - Recommendation
    final = pd.concat([final, lecture[lecture['교수성명'].str.contains(fav_pro)]])
    for pro in recommend['교수성명']:
        for prof in lecture['교수성명']:
            if pro == prof and count != num_prolec:
                final = pd.concat([final, lecture[lecture['교수성명'].str.contains(prof)]])
                count = count + 1
                continue

    final.drop_duplicates(['교과명'], keep='first', inplace=True, ignore_index=False)
    for lec1 in final['교과명']:
        for lec2 in lecture['교과명']:
            if lec1 == lec2:
                lecture = lecture[~lecture['교과명'].str.contains(lec1, na=False, case=False)]

    lecture = lecture.sort_values(by=['점수'], axis=0, ascending=False)
    lecture.drop_duplicates(['교과명'], keep='first', inplace=True, ignore_index=False)
    final = pd.concat([final, lecture])
    print('전공 추천 목록입니다.')
    final.drop(['점수'], axis=1, inplace=True)
    return final

## 3. 민영이 여기다 쓰면 됨