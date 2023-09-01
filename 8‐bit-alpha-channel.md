##  Introduction
The 8-bit alpha channel algorithm works by adjusting each pixel's alpha to match a specific alpha value. The data is first converted into a hexadecimal format to start this process. This is done because hexadecimal only uses 16 characters (`a to f and 0 to 9`), making it efficient. Each of these characters is then given an alpha value. For instance, the character `'0'` is set to an alpha value of `254`. The limitation of this algorithm is that only `8-bit alpha channel` image formats are supported (`TIFF`, `PNG`, and `WebP`); the second limitation is that only opaque images work; every pixel has to have an alpha value of `255`.

## Usage

### CLI
```py
# Format the desired image
stegajs alpha-format --input image.jpg --output image.formatted.png 

# Generate a keystring
stegajs alpha-keys
# // Will return a keystring

# Encode a formatted image with a message
stegajs alpha-encode --plaintext "Hello World" --input "image.formatted.png" --output "image.encoded.png" --keystring "xxxxxxxxxxxxxx:xxxxxxx"
# // This will return a "tag" this is needed to decrypt the message alongside the keystring

# Decode an encoded image
stegajs alpha-decode --input "image.encoded.png" --keystring "xxxxxxxxxxxxxx:xxxxxxx" --tag "xxxxxxxxxx"
# // Will return the decoded message
```

### Module
```js
const stegajs = require('stega.js')

const inputFilePath = 'input.jpg';
const outputFilePath = 'formatted.png';
const encodedFilePath = 'encoded.png';

let keys = {
    key: 'f4837828139f44df29e527724821ac4aec87390fbd661a848da982d1d61d4eae',
    nonce: 'ae05ab3418a45d87f6ac744a'
} // stegajs.alpha.keys();

const text = Buffer.from('Hello, World!', 'ascii');

stegajs.alpha.format(inputFilePath, outputFilePath)

stegajs.alpha.encode(text, outputFilePath, encodedFilePath, keys).then((tag) => {
    console.log(tag)
    keys = tag
    // {
    //    key: 'f4837828139f44df29e527724821ac4aec87390fbd661a848da982d1d61d4eae',
    //    nonce: 'ae05ab3418a45d87f6ac744a',
    //    tag: '83cbb6cd3baf709aff8564c7c3374af7'
    // }
})

stegajs.alpha.decode(encodedFilePath, keys, keys.tag).then(decoded => {
    console.log(decoded.toString('ascii'));
    // Hello, World!
}) 
```

## Diagram
<p align="center">
<img width="70%" src="https://raw.githubusercontent.com/NotReeceHarris/stega.js/2b17ecf543a5a690574dfd2f16758f7d737af380/readme/8-bit-alpha-channel.svg">
</p>