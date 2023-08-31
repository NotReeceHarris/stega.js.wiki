The 8-bit alpha channel algorithm works by adjusting each pixel's alpha to match a specific alpha value. The data is first converted into a hexadecimal format to start this process. This is done because hexadecimal only uses 16 characters (`a to f and 0 to 9`), making it efficient. Each of these characters is then given an alpha value. For instance, the character `'0'` is set to an alpha value of `254`. The limitation of this algorithm is that only `8-bit alpha channel` image formats are supported (`TIFF`, `PNG`, and `WebP`); the second limitation is that only opaque images work; every pixel has to have an alpha value of `255`.

## Diagram
<p align="center">
<img width="70%" src="https://raw.githubusercontent.com/NotReeceHarris/stega.js/2b17ecf543a5a690574dfd2f16758f7d737af380/readme/8-bit-alpha-channel.svg">
</p>