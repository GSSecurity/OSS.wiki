# Testing

## Sample code

```python
# -*- coding: utf-8 -*-
from __future__ import absolute_import, unicode_literals
from steganography.steganography import Steganography

print "hide text to image"
path = "/Users/merryman/Documents/GitHub/steganography/sample/Stallman.jpg"
output_path = "/Users/merryman/Documents/GitHub/steganography/sample/Stallman_out.jpg"
text = 'Hello, this is testing code'
Steganography.encode(path, output_path, text)


print "read secret text from image"
secret_text = Steganograpy.decode(output_path)
print secret_text
```

## Output

```
merryman:sample merryman$ python sample.py
hide text to image
read secret text from image
Hello, this is testing code
```

확인 결과 숨겨진 문자열이 나온 것을 확인할 수 있습니다.