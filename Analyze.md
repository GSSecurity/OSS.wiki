이 부분은 원본 파일에 대한 분석에 대한 간략한 주석을 달아놓은 페이지입니다.


# SECTOR 1 : MAIN

옵션값이 -e면 class의 encode를 실행
옵션값이 -d면 class의 decode를 실행


```python
# -*- coding: utf-8 -*-
from __future__ import absolute_import, unicode_literals

import sys
from PIL import Image
import random

DIST = 8


# Main program
def main():
    if len(sys.argv) == 5 and sys.argv[1] == '-e':   
        # encode
        print("Start Encode")    
        input_image_path = sys.argv[2]               
        output_image_path = sys.argv[3]             
        text = sys.argv[4]                           
        Steganography.encode(input_image_path, output_image_path, text)
        print("Finish:{}".format(output_image_path))
        return
    if len(sys.argv) == 3 and sys.argv[1] == '-d':
        # decode
        input_image_path = sys.argv[2]
        print(Steganography.decode(input_image_path))
        return
    print_help_text()
```

사용법을 출력해주는 함수

```python
def print_help_text():
    print("ERROR: not steganography command")
    print("--------------------------------")
    print("# encode example: hide text to image")
    print("steganography -e /tmp/image/input.jpg /tmp/image/output.jpg 'The quick brown fox jumps over the lazy dog.'")
    print("")
    print("# decode example: read secret text from image")
    print("steganography -d /tmp/image/output.jpg")
    print("")

if __name__ == "__main__":
    main()
```

# SECTOR 2 : CLASS

encode : normalize, hide_text, read_text 순차적 호출
decode : read_text 호출

```python
class Steganography(object):
    @classmethod
    def encode(cls, input_image_path, output_image_path, encode_text):
        """
        hide text to image
        :param input_image_path: str
        :param output_image_path: str
        :param encode_text: str
        """
        normalize(input_image_path, output_image_path)  
        hide_text(output_image_path, encode_text)     
        assert read_text(output_image_path) == encode_text, read_text(output_image_path) 

    @classmethod
    def decode(cls, image_path):
        """
        read secret text from image
        :param image_path: str
        :return: str
        """
        return read_text(image_path)



```

# SECTOR 3 : NORMALIZE

modify_pixel 함수를 거쳐서 DIST의 값이 8인데 r, g, b % DIST 을 실행하여 값이 같은지 확인후,
픽셀의 값이 128보다 크면 -1, 작으면 +1한 값을 리턴

```python

def normalize_pixel(r, g, b):
    """
    pixel color normalize
    :param r: int
    :param g: int
    :param b: int
    :return: (int, int, int)
    """
    if is_modify_pixel(r, g, b):     
        seed = random.randint(1, 3)  
        if seed == 1:
            r = _normalize(r)
        if seed == 2:
            g = _normalize(g)
        if seed == 3:
            b = _normalize(b)
    return r, g, b


    def _normalize(i): 
    if i >= 128:
        i -= 1
    else:
        i += 1
    return i

```

인자값으로 원본 파일과 변환될 파일을 받는데, 원본 이미지 파일의 크기를 토대로 새로운 이미지 파일을 생성 후 for 문을 돌며 RGB 정보를 추출하여 normalize_pixel 을 실행 후, 픽셀의 내용을 새로운 이미지 파일에 저장 후 .png로 확장자 설정


```python

def normalize(path, output): 
    """
    normalize image
    :param path: str
    :param output: str
    """
    img = Image.open(path) 
    img = img.convert('RGB') 
    size = img.size.     
    new_img = Image.new('RGB', size)        

    for y in range(img.size[1]):              
        for x in range(img.size[0]):   
            r, g, b = img.getpixel((x, y)).   
            _r, _g, _b = normalize_pixel(r, g, b) 
            new_img.putpixel((x, y), (_r, _g, _b)) 
    new_img.save(output, "PNG", optimize=True) 

```


# SECTOR 4 : MODIFY

RGB 형태로 매핑 수행

```python
modify

def modify_pixel(r, g, b): 
    """
    pixel color modify
    :param r: int
    :param g: int
    :param b: int
    :return: (int, int, int)
    """
    return map(_modify, [r, g, b])
```
핵심은 이부분, (r%DIST) == (g%DIST) == (b%DIST) == 1.
r채널 모듈러 8, g채널 모듈러 8, b채널 모듈러8 한 값이 모두 1이어야 True.
즉, 수정된 픽셀은 모두 8로 나눴을 때 나머지가 1인 특징이있음.

```python



def is_modify_pixel(r, g, b):
    """
    :param r: int
    :param g: int
    :param b: int
    :return: bool           
    """                                           
    return r % DIST == g % DIST == b % DIST == 1

```

128의 기준으로 i % DIST(==8)을 수행하여 나머지가 1일 경우에 +또는 -1을 해줌

```python
def _modify(i):
    if i >= 128:
        for x in xrange(DIST + 1):
            if i % DIST == 1:
                return i
            i -= 1
    else:
        for x in xrange(DIST + 1):
            if i % DIST == 1:
                return i
            i += 1
    raise ValueError

```




# SECTOR 5 : HIDE TEXT

16진수 형태로 변환된 값을 RGB 형태로 매핑과정을 거쳐 변환할 파일에 저장

```python

def hide_text(path, text):
    """
    hide text to image
    :param path: str
    :param text: str
    """
    text = str(text)         // 입력받은 문자열

    # convert text to hex for write
    write_param = []
    _base = 0
    for _ in to_hex(text):     
        write_param.append(int(_, 16) + _base) 
        _base += 16

    # hide hex-text to image
    img = Image.open(path).   
    counter = 0
    for y in range(img.size[1]):
        for x in range(img.size[0]):
            if counter in write_param:
                r, g, b = img.getpixel((x, y))
                r, g, b = modify_pixel(r, g, b) 
                img.putpixel((x, y), (r, g, b)) 
            counter += 1

    # save
    img.save(path, "PNG", optimize=True)


def to_hex(s):
    return s.encode("hex")


def to_str(s):
    return s.decode("hex")

```


# SECTOR 6 : READ TEXT


width, height에 대한 for문 for 문을 돌면서 카운트값이 0 ~ 15까지 돌음. 16픽셀이 half byte를 표현 (0x0~0xF). 16픽셀중 한놈만 수정된놈.같은 height의 이미지 한줄을 다 읽으면서 값을 half byte 를 계속 저장함. 한줄을 다 읽으면 result를 strjoin 해서 hexstring 으로 만들고, 그것을 to_str 을 이용해 실제 텍스트로 변환함.
수정된 픽셀이면 result 에 현재 카운터값을 저장.
```python
read_text / class

def read_text(path):
    """
    read secret text from image
    :param path: str
    :return: str
    """
    img = Image.open(path)
    counter = 0
    result = []
    for y in range(img.size[1]):
        for x in range(img.size[0]):
            r, g, b = img.getpixel((x, y)) 
            if is_modify_pixel(r, g, b): // 수정된 픽셀인지 확인 
                result.append(counter) 
            counter += 1
            if counter == 16:
                counter = 0
    return to_str(''.join([hex(_)[-1:] for _ in result])) 

```