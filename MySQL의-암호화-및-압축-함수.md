# MySQL의 암호화 및 압축 함수

MySQL은 일반적인 질의문 외에도 암호화 및 압축 함수를 제공합니다. 

저희는 Dovecot SASL의 인증 시스템을 위해 MySQL을 사용하여 SHA512-CRYPT 방식으로 비밀번호를 암호화하였습니다.

## 암호화 함수

- AES_ENCRYPT(str, key_str)
- AES_DECRYPT(crypt_str, key_str)

AES_ENCRYPT()와 AES_DECRYPT()는 AES(Advanced Encryption Standard) 알고리즘을 사용하여 데이터를 암호화와 복호화를 할 수 있습니다. 


- SHA1(str), SHA(str)

str을 입력받아 SHA(Secure Hash Algorithm)를 적용한 결과를 반환합니다.
```mysql
mysql> SELECT SHA1('abc');
        -> 'a9993e364706816aba3e25717850c26c9cd0d89d'
```

이외에도 DES_DECRYPT, DES_ENCRYPT, MD5, SHA2 등 암호화를 위한 다양한 함수들이 존재합니다.

## 압축 함수

- COMPRESS(string_to_compress)

문자열을 압축하여 바이너리 문자열을 반환합니다. 해당 함수는 zlib 와 같은 압축 기능으로 동작합니다.
```mysql
mysql> SELECT LENGTH(COMPRESS(REPEAT('a',1000)));
        -> 21
mysql> SELECT LENGTH(COMPRESS(''));
        -> 0
mysql> SELECT LENGTH(COMPRESS('a'));
        -> 13
mysql> SELECT LENGTH(COMPRESS(REPEAT('a',16)));
        -> 15
```

- UNCOMPRESS(string_to_uncompress)

COMPRESS로 압축된 문자열을 다시 원래 상태의 문자열로 압축을 해제합니다. 만약 COMPRESS로 압축되지 않은 문자열을 넣었을 경우 NULL을 반환합니다.
```mysql
mysql> SELECT UNCOMPRESS(COMPRESS('any string'));
        -> 'any string'
mysql> SELECT UNCOMPRESS('any string');
        -> NULL
```

### 참고
[Encryption and Compression Functions](https://dev.mysql.com/doc/refman/5.5/en/encryption-functions.html#function_aes-encrypt)