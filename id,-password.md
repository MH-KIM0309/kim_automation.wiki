    username_field = driver.find_element(By.ID, "username")  # ID는 실제 요소에 맞게 수정 필요
    username_field.send_keys("admin")

    # 비밀번호 입력
    password_field = driver.find_element(By.ID, "password")  # ID는 실제 요소에 맞게 수정 필요
    password_field.send_keys("5tkatjd!")

    # 로그인 버튼 클릭
    login_button = driver.find_element(By.ID, "login-button")  # ID는 실제 요소에 맞게 수정 필요
    login_button.click()

    # 작업 완료 후 잠시 대기
    time.sleep(5)

[ver2.docx](https://github.com/user-attachments/files/18478138/ver2.docx)
