### Using STM32CubeMX on Linux
***

CubeMX is becoming quite useful tool for STM32 users. Here is quick guide how to generate projec, compile it using gcc and flash it to MCU using openOCD. 

1. First you need to download the latest CubeMX package from STM web site:

    http://www.st.com/web/catalog/tools/FM147/CL1794/SC961/SS1743/PF259242?sc=microxplorer

2. CubeMX is written in java so it can be run on every system with JavaJDK. To check if your system have java installed type: ```java -version```.

3. Next you have to run installer: ```java -jar SetupSTM32CubeMX-x.x.x.exe```.

4. After installation you can run CubeMX by typing this command: ```java -jar STM32CubeMX.exe```.

   If everything went good you should see this:

   ![Project screen](http://i63.tinypic.com/28bfblx.jpg)

   In this tutorial I will use STM32F3Discovery board (MB1035B) with STM32F303VCT6 chip.

   ![](http://www.st.com/st-web-   ui/static/active/en/fragment/product_related/rpn_information/board_photo/stm32f3discovery.jpg)

5. Click new project and pick STM32F303VCT6 MCU from the list (you can choose discovery board instead and skip next step)

6. Check PE15 pin and Select GPIO_Output. Next right click and type label (LED)

In this guide I was using:
* Fedora 22
* openjdk version "1.8.0_60"
* Python 2.7.10