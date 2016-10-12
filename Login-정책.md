[비밀번호 저장일 경우]

처음 load시에 토큰이 있는지 확인 후 있으면 메인 화면으로 간다.
expired와, refresh expired 토큰을 보고 갱신한다.
cookie에 refresh 토큰을 1달로 하고 잡는다.
사용자가 접속해 있을 때, 1시간 마다, cookie를 재 갱신한다.(access token, refresh token)
4-1. angular.lock을 실행한다. 4-2. 클라이언트 단에서 access token이 만료 체크를 하고, 만료가 되었으면 서버로 refresh token을 보내고, 검증후에 검증이 되면, 새로 token과 refresh토큰을 발행하여 클라이언트에게 보낸다. 클라이언트는 서버로부터 받은 토큰으로 쿠키를 update하고, http헤더도 update한다. ** idle은 체크할 필요가 없다.(user의 부주의로 된다.) ** 로그 아웃 시에 쿠키는 다 지운다. 화면을 끄더라고 쿠키는 삭제하지 않는다.
[비밀번호 저장이 아닐 경우]

처음 load시에 토큰이 있는지 확인 한다.
로그인 화면으로 이동 시킨다.
로그인 성공 시 2시간의 기한을 가진 토큰을 생성 받는다.
cookie에 토큰을 저장하고, 2시간 동안 토큰을 가지고 있도록 한다.
timer로 1시간 마다 cookie에 있는 토큰을 재 발행해준다. ** 화면을 끄거나, 로그아웃 시에는 토큰을 삭제한다. ** idle이 30분 일 때는 클라이언트 단에서 alter을 띄우고, 로그아웃 시킨다. ng-idle
[user 를 삭제한 경우에는 ]

DB에서 해당 user를 없앤다. ** token을 탕취해서 사용한다고 해도, expired가 2시간이기 때문에, 2시간 뒤에는 이용을 못하게 되어 있다.
[ sign in ]

DB에서 해당 유져가 있는지 확인
패스워드 확인
토큰 발행
토큰은 JWE로 암호화하고 (payload 같은 경우..)
https로 한다.

[토큰]
payload에 아래와 같이 수행 후, JWE로 암호화 한다.
{
userid : xxx@xxx.com
refreshToken : sss.sss.sss
role : user,
expired : 2 hour
}