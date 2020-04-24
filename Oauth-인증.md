### Oauth 인증 로직
1. 로그인 폼으로 받은 정보로 accessToken, refreshToken을 요청 (Basic Token)
2. 이때 받은 accessToken을 헤더에 넣으면 다른 API들 사용 가능함 (Bearer Token)
3. 시간이 지나 accessToken이 만료되었을 경우 헤더에 refreshToken을 넣고 토큰 갱신

### 참고
- Accept 타입이 명시된 일부 API는 헤더에 똑같이 설정해줘야 통신 가능함

### 토큰 타입
- Basic : Access Token 발급 전 사용
    - 헤더엔 `$CLIENT_ID:$CLIENT_SECRET` 형식으로 Base64 인코딩해서 넣어야함
- Bearer : Access Token 발급 후 사용

### 토큰 재발급 방식
- retrofit response 커스텀
- errorBody 파싱했을 때 description이 `Invalid token`이면 갱신 요청함 -> 갱신 성공하면 request 다시 시도함
```
inline fun <T> retrofitCallback(
    crossinline fn: (Response<T>?, Throwable?) -> Unit
): Callback<T> {
    return object : Callback<T> {
        override fun onResponse(call: Call<T>, response: Response<T>) {
            if (!response.isSuccessful && NetworkUtil.isInvalidTokenErr(response.errorBody())) {
                val refreshResponse = runBlocking {
                    SignRepository.refreshToken()
                }
                if (refreshResponse == null) {
                    fn(response, null)
                    return
                }
                if (refreshResponse.isSuccessful && refreshResponse.body() != null) {
                    call.clone().enqueue(this)
                    return
                }
            }
            fn(response, null)
        }

        override fun onFailure(call: Call<T>, t: Throwable) {
            fn(null, t)
        }
    }
}
```