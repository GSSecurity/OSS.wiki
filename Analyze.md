

- SECTOR 1 : MAIN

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
    if len(sys.argv) == 5 and sys.argv[1] == '-e':   //인코딩 옵션 값 -e 확인 
        # encode
        print("Start Encode")    
        input_image_path = sys.argv[2]               //인코딩할 그림파일
        output_image_path = sys.argv[3]              //결과 그림파일
        text = sys.argv[4]                           //스테가노 작업할 메시지
        Steganography.encode(input_image_path, output_image_path, text) //클래스 normalize, hide_text 수행
        print("Finish:{}".format(output_image_path))
        return
    if len(sys.argv) == 3 and sys.argv[1] == '-d': //디코딩 옵션 값 -d 확인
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


```python
- SECTOR 2 : CLASS

class Steganography(object):
    @classmethod
    def encode(cls, input_image_path, output_image_path, encode_text):
        """
        hide text to image
        :param input_image_path: str
        :param output_image_path: str
        :param encode_text: str
        """
        normalize(input_image_path, output_image_path)  // normalize 실행 
        hide_text(output_image_path, encode_text)      // 픽셀의 매핑작업 수행
        assert read_text(output_image_path) == encode_text, read_text(output_image_path) //문자열 확인 부분

    @classmethod
    def decode(cls, image_path):
        """
        read secret text from image
        :param image_path: str
        :return: str
        """
        return read_text(image_path)





- SECTOR 3 : NORMALIZE

normalize

def normalize_pixel(r, g, b):
    """
    pixel color normalize
    :param r: int
    :param g: int
    :param b: int
    :return: (int, int, int)
    """
    if is_modify_pixel(r, g, b):     // DIST의 값이 8인데 r, g, b % DIST 을 실행하여 값이 같은지 확인 
        seed = random.randint(1, 3)  
        if seed == 1:
            r = _normalize(r)
        if seed == 2:
            g = _normalize(g)
        if seed == 3:
            b = _normalize(b)
    return r, g, b


    def _normalize(i): // 픽셀의 값이 128보다 크면 -1, 작으면 +1한 값을 리턴
    if i >= 128:
        i -= 1
    else:
        i += 1
    return i


def normalize(path, output): // 인자값으로 원본 파일, 변환될 파일
    """
    normalize image
    :param path: str
    :param output: str
    """
    img = Image.open(path) // 원본 이미지 파일 열기
    img = img.convert('RGB') // RGB로 변환
    size = img.size.     // img의 크기를 size 변수에 저장
    new_img = Image.new('RGB', size)         // 변환될 파일을 원본의 크기와 똑같이 생성

    for y in range(img.size[1]):              
        for x in range(img.size[0]):   // 가로 세로를 for 문
            r, g, b = img.getpixel((x, y)).   // 픽셀의 RGB 정보를 추출해서 저장
            _r, _g, _b = normalize_pixel(r, g, b) // normalize_pixel 호출
            new_img.putpixel((x, y), (_r, _g, _b)) // 픽셀의 내용 저장
    new_img.save(output, "PNG", optimize=True) // 변환될 파일을 png 파일로 저장 





- SECTOR 4 : MODIFY


modify

def modify_pixel(r, g, b): // rgb 형태로 매핑하는 과정을 수행
    """
    pixel color modify
    :param r: int
    :param g: int
    :param b: int
    :return: (int, int, int)
    """
    return map(_modify, [r, g, b])


def is_modify_pixel(r, g, b):
    """
    :param r: int
    :param g: int
    :param b: int
    :return: bool           // 255 = 8 * 31 + 7
    """                                          //DIST DEFINE = 8 
    return r % DIST == g % DIST == b % DIST == 1 //수정된 파일은 나머지 값이 무조건 1이 나옴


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






- SECTOR 5 : HIDE TEXT


hide text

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
    for _ in to_hex(text):     //16진수 형태로 변환
        write_param.append(int(_, 16) + _base) 
        _base += 16

    # hide hex-text to image
    img = Image.open(path).   //normalize에서 만든 변환될 파일 불러옴
    counter = 0
    for y in range(img.size[1]):
        for x in range(img.size[0]):
            if counter in write_param:
                r, g, b = img.getpixel((x, y))
                r, g, b = modify_pixel(r, g, b) // rgb 형태로 매핑
                img.putpixel((x, y), (r, g, b)) // 값을 변환될 파일에 저장
            counter += 1

    # save
    img.save(path, "PNG", optimize=True)


def to_hex(s):
    return s.encode("hex")


def to_str(s):
    return s.decode("hex")







- SECTOR 6 : READ TEXT


width, height에 대한 for문 for 문을 돌면서 카운트값이 0 ~ 15까지 돌음. 16픽셀이 half byte를 표현 (0x0~0xF). 16픽셀중 한놈만 수정된놈.같은 height의 이미지 한줄을 다 읽으면서 값을 half byte 를 계속 저장함. 한줄을 다 읽으면 result를 strjoin 해서 hexstring 으로 만들고, 그것을 to_str 을 이용해 실제 텍스트로 변환함.
수정된 픽셀이면 result 에 현재 카운터값을 저장.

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