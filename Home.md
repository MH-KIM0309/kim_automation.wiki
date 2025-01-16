
import numpy as np
import matplotlib.pyplot as plt
import time
import pandas as pd
import cv2
from PyQt5.QtWidgets import QApplication, QLabel, QPushButton, QVBoxLayout, QLineEdit, QListWidget, QFormLayout, \
    QWidget, QHBoxLayout
from PyQt5.QtCore import Qt
from PyQt5.QtGui import QPixmap, QImage
from selenium import webdriver
from selenium.webdriver.common.keys import Keys


def get_grid_from_angle(angle):
    """
    각도를 입력받아 해당하는 3x3 격자의 위치를 반환
    """
    angle = float(angle) % 360  # 입력을 숫자로 변환하고 0~360 범위 유지
[코드.docx](https://github.com/user-attachments/files/18441539/default.docx)

    # 각도별 대응하는 격자 위치
    angle_to_position = [
        (0, 22.5, (0, 1)),  # 상 (↑)
        (22.5, 67.5, (0, 2)),  # 우상 (↗)
        (67.5, 112.5, (1, 2)),  # 우 (→)
        (112.5, 157.5, (2, 2)),  # 우하 (↘)
        (157.5, 202.5, (2, 1)),  # 하 (↓)
        (202.5, 247.5, (2, 0)),  # 좌하 (↙)
        (247.5, 292.5, (1, 0)),  # 좌 (←)
        (292.5, 337.5, (0, 0)),  # 좌상 (↖)
        (337.5, 360, (0, 1)),  # 상 (↑), 360도 경계 처리
    ]

    for start, end, pos in angle_to_position:
        if start <= angle < end:
            return pos
    return None


def draw_grid(angle):
    """ 3x3 격자를 그리고 해당하는 방향을 빨갛게 색칠, 격자선 추가 """
    grid = np.ones((3, 3, 3))  # 3x3 격자, 흰색(RGB: 1,1,1)
    grid[1, 1] = [0.5, 0.5, 0.5]  # 중앙(기준점) 회색

    position = get_grid_from_angle(angle)
    if position:
        grid[position] = [1, 0, 0]  # 해당 방향 빨간색

    fig, ax = plt.subplots()
    ax.imshow(grid)

    # 격자선 추가
    for i in range(1, 3):
        ax.axhline(i - 0.5, color='black', linewidth=2)
        ax.axvline(i - 0.5, color='black', linewidth=2)

    ax.set_xticks([])
    ax.set_yticks([])
    ax.grid(False)

    # 이미지로 저장
    plt.savefig('detection_result.png')
    plt.close()

    # OpenCV로 이미지 읽기
    img = cv2.imread('detection_result.png')
    img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
    return img


def update_detection_result(label, angle):
    # Draw grid and update QLabel
    grid_img = draw_grid(angle)
    height, width, channel = grid_img.shape
    bytes_per_line = 3 * width
    q_img = QImage(grid_img.data, width, height, bytes_per_line, QImage.Format_RGB888)
    pixmap = QPixmap.fromImage(q_img)
    label.setPixmap(pixmap)


# 데이터 기록을 위한 리스트
angle_data = []

logging_active = False  # 상태 플래그를 전역 변수로 설정


def save_to_excel():
    """ 기록된 데이터를 엑셀 파일로 저장 """
    firmware_version = "1.0.0"  # 고정된 펌웨어 버전
    app_version = "1.0.0"  # 고정된 앱 버전

    # 데이터 프레임 생성
    df = pd.DataFrame(angle_data, columns=['Timestamp', 'Angle'])
    df['Type'] = 'Gunshoot'
    df['Firmware Version'] = firmware_version
    df['App Version'] = app_version

    # 순번 컬럼 추가
    df.insert(0, 'No.', range(1, len(df) + 1))

    # 컬럼 순서 재배치
    df = df[['No.', 'Timestamp', 'Type', 'Angle', 'Firmware Version', 'App Version']]

    # 사용자 지정 파일명 가져오기
    file_name = file_name_input.text()
    if not file_name.endswith(".xlsx"):
        file_name += ".xlsx"

    # 엑셀로 저장 (자동 열 너비 조정)
    try:
        with pd.ExcelWriter(file_name, engine='openpyxl') as writer:
            df.to_excel(writer, index=False, sheet_name='Log')
            worksheet = writer.sheets['Log']
            for column_cells in worksheet.columns:
                max_length = max(len(str(cell.value)) for cell in column_cells if cell.value)
                adjusted_width = max_length + 2
                worksheet.column_dimensions[column_cells[0].column_letter].width = adjusted_width

        print(f"로그가 '{file_name}' 파일로 저장되었습니다.")
        log_list.addItem(f"Log saved as: {file_name}")
    except Exception as e:
        print(f"파일 저장 중 오류 발생: {e}")
        log_list.addItem(f"Error saving file: {e}")
        print("파일 저장이 취소되었습니다.")
        print("파일 저장이 취소되었습니다.")
    df['Type'] = 'Gunshoot'
    df['Firmware Version'] = firmware_version
    df['App Version'] = app_version

    # 컬럼 순서 재배치
    df = df[['Timestamp', 'Type', 'Angle', 'Firmware Version', 'App Version']]

    # 엑셀로 저장 (자동 열 너비 조정)
    with pd.ExcelWriter('angle_log.xlsx', engine='openpyxl') as writer:
        df.to_excel(writer, index=False, sheet_name='Log')
        worksheet = writer.sheets['Log']
        for column_cells in worksheet.columns:
            max_length = max(len(str(cell.value)) for cell in column_cells if cell.value)
            adjusted_width = max_length + 2
            worksheet.column_dimensions[column_cells[0].column_letter].width = adjusted_width

    print("로그가 'angle_log.xlsx' 파일로 저장되었습니다.")


if __name__ == "__main__":
    app = QApplication([])
    window = QWidget()
    window.setWindowTitle("Detection Result")
    window.resize(800, 600)  # 창 크기 조정 (2배로 확대)

    # UI 요소
    layout = QVBoxLayout()

    # IP, ID, PW 입력 폼
    form_layout = QFormLayout()
    ip_input = QLineEdit()
    id_input = QLineEdit()
    pw_input = QLineEdit()
    pw_input.setEchoMode(QLineEdit.Password)  # 비밀번호 가리기
    form_layout.addRow("IP Address:", ip_input)
    form_layout.addRow("User ID:", id_input)
    form_layout.addRow("Password:", pw_input)


    # Enter 버튼 추가
    def apply_credentials():
        ip = ip_input.text()
        user_id = id_input.text()
        password = pw_input.text()
        if ip and user_id and password:

            ip_input.setEnabled(False)
            id_input.setEnabled(False)
            pw_input.setEnabled(False)

            # Launch Chrome and navigate to IP
            try:
                options = webdriver.ChromeOptions()
                options.add_argument("--start-maximized")
                driver = webdriver.Chrome(options=options)
                driver.get(f"http://{ip}")

                # Wait for the page to load and input credentials
                time.sleep(2)
                username_field = driver.find_element("name", "username")
                password_field = driver.find_element("name", "password")

                username_field.send_keys(user_id)
                password_field.send_keys(password)
                password_field.send_keys(Keys.RETURN)

                log_list.addItem("Browser launched and credentials applied.")
            except Exception as e:
                log_list.addItem(f"Error launching browser: {e}")
        else:
            log_list.addItem("All fields (IP, ID, Password) must be filled.")


    credentials_enter_button = QPushButton("Apply")
    credentials_enter_button.clicked.connect(apply_credentials)
    form_layout.addRow("", credentials_enter_button)
    layout.addLayout(form_layout)

    result_label = QLabel()
    layout.addWidget(result_label)

    # Angle 입력 필드와 Enter 버튼
    angle_input_layout = QHBoxLayout()
    angle_input = QLineEdit()
    angle_input.setPlaceholderText("Enter angle value")
    enter_button = QPushButton("Enter")
    angle_input_layout.addWidget(angle_input)
    angle_input_layout.addWidget(enter_button)
    layout.addLayout(angle_input_layout)

    # 로그 리스트
    log_list = QListWidget()
    layout.addWidget(log_list)

    # 파일명 입력 필드 추가
    file_name_input = QLineEdit()
    file_name_input.setPlaceholderText("Enter Excel file name (default: angle_log.xlsx)")
    file_name_input.setText("angle_log.xlsx")
    layout.addWidget(file_name_input)


    # Start 버튼 클릭 시
    def start_logging():
        global logging_active
        logging_active = True
        enter_button.setEnabled(True)  # Enter 버튼 활성화


    start_button = QPushButton("Start Logging")
    start_button.clicked.connect(start_logging)
    layout.addWidget(start_button)


    # Enter 버튼 클릭 시
    def enter_angle():
        if logging_active:
            angle = angle_input.text()
            if angle:
                try:
                    angle = float(angle)
                    timestamp = time.strftime('%Y-%m-%d %H:%M:%S')
                    angle_data.append((timestamp, angle))
                    update_detection_result(result_label, angle)
                    log_list.addItem(f"{timestamp} | Angle: {angle}")
                    angle_input.clear()
                except ValueError:
                    log_list.addItem("Invalid angle input")


    enter_button.clicked.connect(enter_angle)
    enter_button.setEnabled(False)  # 초기 상태에서 비활성화


    # Finish 버튼 클릭 시
    def finish_logging():
        global logging_active
        logging_active = False
        enter_button.setEnabled(False)  # Enter 버튼 비활성화
        save_to_excel()


    finish_button = QPushButton("Finish Logging")
    finish_button.clicked.connect(finish_logging)
    layout.addWidget(finish_button)

    # 하단에 펌웨어 및 앱 버전 출력
    version_label = QLabel("Firmware Version: 1.0.0 | App Version: 1.0.0")
    version_label.setAlignment(Qt.AlignRight | Qt.AlignBottom)
    layout.addWidget(version_label)

    window.setLayout(layout)
    window.show()
    app.exec_()
