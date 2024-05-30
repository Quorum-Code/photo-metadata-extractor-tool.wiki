# Overall Process Guidelines

1. Review which process-mode you will be using. Pair-Photo processing has some restrictions, such as, photos must be taken in order: SuDoc then title page. Single-Photo processing works regardless of image ordering.

2. Make sure your device takes photos in an acceptable format. (JPEG, PNG, and many common photo formats)

*iPhones may produce '.heic' photos, this format is not machine-processable. A file converter must be used before extraction, you can find one [here](https://cloudconvert.com/heic-to-jpg).*

3. Read the image-taking guidelines, taking better photos results in more accurate records being acquired.

* Images should also be taken in the order they should be processed in, as they will be ordered by the date created.

* *Note: There are no restrictions on the size of image files*

## Image Taking Guidelines

1. Minimize extraneous text, all text in an image will be extracted.

2. Make sure that the final photos are properly oriented. Any photos that are not correctly rotated will be misinterpreted and result in no or bad results.

## Examples for taking good Photos

### Extraneous Text

This is a particularly difficult document to photograph, it has a wide title and has non-SuDoc text below the Sudoc call number.

| Example Text | Image Example | Extracted Text|
|-|-|-|
| Misinterpreted Photo | <img src="https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/5bd45da4-44fb-4cb7-aaa4-5ec6c9f9b37c" width=400 /> | DOCS S 1.71/2 1981 supp. [printed guide] CU |
| Best Case Photo      | <img src="https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/b2a9d31d-b353-4661-9ce8-99529414e365" width=400 /> | DOCS S 1.71/2 1981 |

## Examples of acceptable image pairs

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/6c5c7b0e-50e4-43f8-83b5-de16a46d8ec4)
![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/249a1afc-5baf-4c8a-a703-3fd48f23c889)
![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/ff9194a9-c680-4354-aaff-40bbc426b4dd)
![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/aa5a5cba-f30c-4b41-a544-5092e0f40a1b)
![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/be184d4b-fda1-4447-a3b5-8df5faff22a2)
![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/db5e5122-1fbb-496b-b300-681d2c1cd39b)
![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/38befacc-2c8e-4435-be8b-e9d28f2709f1)

## Examples of images with problems and explanations

* Half the text in the image is faded
* The background design may be misinterpreted as text

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/ebe4a4f8-c484-4ef3-9898-d2a89efed2e4)

***

* Very blurry photo with bad lighting

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/7c324748-4c86-4a1c-b8a4-7d6f91aa1356)

***

* Some of the text in the back of the page adds noise to the image and distorts the extraction

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/9c567526-8533-44be-8035-c0d10e24d3de)

***

* Very non-linear lines may throw off the ordering on the bounding boxes drawn around the text so while the words may be extracted correctly, they may not be in the correct order

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/a6e28e25-c55a-4721-ba67-43475e9f0abb)

***

* The extraction here should be fine but extra text such as the 'HUMBOLDT STATE COLLEGE' at the bottom will also be read and written

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/3f23a008-9cb0-4518-b878-0838caeb5851)

***

* The distortion on 'p95' makes the text difficult to read
* Text on a book spine cannot be read if it is vertical or not properly oriented in the photo
* This image could work if it were rotated so that the text was horizontal

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/49f1219f-381d-4dd3-8654-5389ba7ad1b7)

***

* The text is cut off and the lighting adds further noise to the areas with text

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/8c610f48-00b0-4dfa-a0d9-d179b4d8a60f)

***

* The contrast will distort the extraction on 'Statistical' and 'United'

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/46a20caa-68fc-458b-9eb7-45671509851d)

***

* The spare text here will also be extracted

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/cade6d5a-a868-4832-ae70-1e47523b39a5)

***

* Small text can be extracted but is much more error prone

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/2d1d872b-e396-46dd-b530-43a0e5436e3c)







