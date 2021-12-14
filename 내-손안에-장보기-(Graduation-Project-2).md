## Introduction 
![logo](https://user-images.githubusercontent.com/72693779/145971496-719287d7-0176-4825-8dfd-7dd34e8f7d3e.png)<br/>
**‘내 손안의 장보기’** is an application that helps reasonable shopping by comparing prices in offline and online markets. Briefly, if you take a picture of an item you want to compare prices offline, You can find the product by recognizing the product and price tag from the image you shot. It's a way to compare the lowest price in the online market with the offline price list. <br/><br/>
This project is an Undergraduate Graduation Project of the School of Computing, Gachon University in South Korea. 

## Motivation & Objective
Unlike in the past, there are tens of thousands of online markets in addition to numerous offline markets. In the offline market, the price of goods varies widely from market brand to market, and the online market is also the same.<br/><br/>
In this situation, even though it is sometimes the same brand, online prices may be higher than offline prices or vice versa. In this case, for reasonable consumption of consumers, we considered comparing the price of goods in the offline market with online. <br/><br/>
**Therefore, ‘내 손안의 장보기’ helps consumers make reasonable choices even in offline markets.**

## Key Features
* **If you take a barcode or image with a camera, you can check the information of the online shopping mall about the product.**

* **Searching history, Check product information etc.**

## Technology
* **Barcode scan**<br/>
Using zxing library, you can extract barcode numbers from photos taken with the camera.

* **Web Crawling**<br/>
(1) Web crawling by barcode number to find out the name of the product.<br/>
(2) Web crawling by product name to find out the lowest price among other shopping malls.<br/>

* **OCR**<br/>
Recognizing English sentences using Python's tesseract (information on products)<br/>

* **Image Recognition (in development)**<br/>
If you take a picture of a product with a camera, you can check what product it is.<br/>

## Presentation 
* [Youtube](https://www.youtube.com/watch?v=7TvPDITzIf0)
* [PPT](https://github.com/Gachon-Graduate-Project/G2-Wiki/files/7710516/Graduation.Project2.pptx)

## Team Members
* **201633841 이강욱 - rkddnrdl97@naver.com**
* **201635820 신민오 - luciano97@gachon.ac.kr**
* **201835420 김민지 - rang5000@gachon.ac.kr**

