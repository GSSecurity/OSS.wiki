# 결과

저희 GSS조는 이번 프로젝트를 통해 Steganography라는 python 소스코드를 분석하여 원하는 기능들을 추가한 뒤 웹으로 구현하는 작업을 진행하였습니다.


## 확장자 관련 예외 처리

```python
available_list = ['jpg', 'gif', 'png', 'bmp', 'ico']
try:
    signature = sys.argv[2].split('.')[1]
except:
    print("There is no extension!!")
    return

if not signature.lower() in available_list:
    if not signature.lower() in available_list:
        print(signature + " is not supported extension!!")
        return

```

확장자가 없는 경우나, 지원하지 않는 확장자인 경우 예외 처리를 하였습니다.

## secret key

```python
def keyInput(secretKey):
    encryptedKey = hashlib.sha256()
    encryptedKey.update(secretKey)
    return encryptedKey.hexdigest()
```

secret key는 인자를 받는 식으로 처리를 하였고, 임의로 읽기 못하게 sha256으로 해쉬를 했습니다.

```python
    secretCode = keyInput(sys.argv[3])
    secretCodeLength = len(secretCode)

    result = Steganography.decode(input_image_path)

    leakSecretCode = result[0:secretCodeLength]
    if (secretCode == leakSecretCode):
        print("Your secret message was \"%s\"" % result[secretCodeLength:])
    else:
        print("You are not permited!!")
    return
```

secret key를 받아 해쉬를 하고 문자열 비교를 통해 키가 맞는지 확인합니다.

## 입출력 파일 차이

```python
	print("Input Image Size : %d" % os.path.getsize(input_image_path))
	print("Output Image size : %d" % os.path.getsize(output_image_path))
```

입력 파일과 출력 파일의 크기를 보여줍니다.

## checksum 구현

```python
	imgCh = Image.open(input_image_path)
    checkPixel = imgCh.getpixel((0, 0))
    if checkPixel == (33, 0, 0):
        print "Already encoded!!"
    else:
        Steganography.encode(input_image_path, output_image_path, text)
```

특정 값에 인코딩 여부를 알 수 있는 체크섬 값을 구현

인코딩이 되 있는 경우라면 "이미 인코드됨"으로 예외 처리

## 웹 구현 화면

http://gss.jaeil.wiki or http://13.124.123.107

### 인코딩 화면

![](http://cfile10.uf.tistory.com/image/99F557335A27F4B2222D76)

### 디코딩 화면 

![](http://cfile30.uf.tistory.com/image/99F53D335A27F4B03986B0)