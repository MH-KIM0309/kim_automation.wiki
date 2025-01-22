import requests

def get_sound_classification_data():
    # API URL
    url = "http://192.168.55.11/opendsdk/wiseai/configuration/soundclassification"

    # 인증 정보 (필요 시)
    username = "your_username"  # 사용자 이름
    password = "your_password"  # 비밀번호

    try:
        # GET 요청 보내기
        response = requests.get(url, auth=(username, password))

        # 상태 코드 확인
        if response.status_code == 200:
            # JSON 응답 데이터 파싱
            data = response.json()

            # 'classtype'와 'directionarray' 추출
            classtype = data.get("classtype")
            directionarray = data.get("directionarray")

            # 결과 출력
            print("==== Sound Classification Data ====")
            print("Classtype:", classtype)
            print("DirectionArray:", directionarray)
            return classtype, directionarray
        else:
            # 에러 상태 코드 처리
            print(f"Error: HTTP {response.status_code} - {response.reason}")
            return None, None

    except requests.exceptions.RequestException as e:
        # 네트워크 요청 실패 처리
        print(f"Request failed: {e}")
        return None, None


if __name__ == "__main__":
    # 함수 호출 및 데이터 출력
    classtype, directionarray = get_sound_classification_data()

    # 추가 처리 가능
    if classtype and directionarray:
        print("\nData retrieved successfully!")
    else:
        print("\nFailed to retrieve data.")
[cgis.docx](https://github.com/user-attachments/files/18506588/cgis.docx)
