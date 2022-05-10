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