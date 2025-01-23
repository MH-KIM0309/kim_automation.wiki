AI_ver = requests.get('http://192.168.55.11/opensdk/WiseAI/configuration/misc/aiversion',auth=HTTPDigestAuth('admin','5tkatjd!'))
App_ver = requests.get('http://192.168.55.11/stw-cgi/opensdk.cgi?msubmenu=apps&action=view',auth=HTTPDigestAuth('admin','5tkatjd!'))
FW_ver = requests.get('http://192.168.55.11/stw-cgi/system.cgi?msubmenu=deviceinfo&action=view&',auth=HTTPDigestAuth('admin','5tkatjd!'))
        # 상태 코드 확인
[default (1).docx](https://github.com/user-attachments/files/18522556/default.1.docx)
