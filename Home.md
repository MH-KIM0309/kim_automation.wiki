#오디오 디바이스를 index를 통해 변경하기
import subprocess
import random
import time

for i in range(5):
    number = random.randint(1,3)
# 변경할 오디오 디바이스의 이름 또는 ID
    device_Index = number

# PowerShell 명령어
    powershell_command = f'Set-AudioDevice -Index "{device_Index}"'
    if device_Index ==1:
        powershell_command2 = "nircmd.exe setsysvolume 0"
    elif device_Index ==2:
[sample.zip](https://github.com/user-attachments/files/18822729/sample.zip)

        powershell_command2 = "nircmd.exe setsysvolume 32768"
    else:
        powershell_command2 = "nircmd.exe setsysvolume 65536"
    # PowerShell 명령어 실행
    result = subprocess.run(['powershell', powershell_command], stdout=subprocess.PIPE, text=True)
    result2 = subprocess.run(['powershell', powershell_command2], stdout=subprocess.PIPE, text=True)
# 실행 결과 출력
    print(result.stdout)
    time.sleep(5)
    i += 1