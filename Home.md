https://developers.facebook.com/ 개발자 사이트에 접속.

새 앱을 등록하고 패키지이름과 메인액티비티이름을 설정.

개발용 키 해시는 먼저 컴퓨터에 OpenSSL설치가 되어 있어야 한다.

http://slproweb.com/products/Win32OpenSSL.html 에 접속하여 컴퓨터의 비트(32,64)에 맞는 버젼을 설치한다.(light버젼 말고)

C:드라이브에 OpenSSL이 설치가 되는데 환경변수 path에 bin폴더의 위치를 추가한다.

커맨드창을 열고 사용자폴더 아래에 .android폴더로 이동한다.

keytool -exportcert -alias androiddebugkey -keystore debug.keystore | openssl sha1 -binary | openssl base64

를 입력하면 암호를 입력하는 창이나오는데 그냥 엔터치면 해시키를 얻을 수 있다.

커맨드 창에서 복사하기 위해서는 오른쪽 마우스에서 표시하기를 누른후 드래그 후에 엔터

앱검수에서 공개설정으로 바꾼다.

그 후 앱설정에 테스처를 추가하고 안드로이드상에서 sdk를 추가하고 코드를 작성.