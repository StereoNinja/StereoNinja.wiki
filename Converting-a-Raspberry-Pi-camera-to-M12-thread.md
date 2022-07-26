This guide shows how to convert a Raspberry Pi camera to M12 thread (a.k.a. S-mount) using a 3d printed fixture

Items needed:
* an (original) Raspberry Pi v2 camera
* 3d printed lens holder (https://www.thingiverse.com/thing:2961218)
* 2x M2.5 screws
* small piece of strong, double-side sticky tape, e.g. thin VHB tape <1mm thickness

**For all steps: be careful! Do not damage the sensor, the cable or the connectors!**

Follow this guide at your own risk! This documentation is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE.


***


First unplug the camera connector using a screw driver or your fingernails. 

![Image600804205072688157](https://user-images.githubusercontent.com/640901/180840408-e752dd4d-77e6-431b-a425-de8622d79a8b.jpg)
![Image6736906115495920058](https://user-images.githubusercontent.com/640901/180840483-92c97010-6a1f-447b-bb2f-adb5fbbdb148.jpg)
![Image3973657682711922051](https://user-images.githubusercontent.com/640901/180840537-f2b26732-12ce-4239-b371-da4f1266e87f.jpg)
![Image928667062888910871](https://user-images.githubusercontent.com/640901/180841972-d87abd53-bece-4547-88a8-d6abeb6aac22.jpg)

Then carefully lift off the camera module and remove the glue under it (we need to replace it, as we need to make sure the sensor sits flat on the PCB)

![Image1098017799371113776](https://user-images.githubusercontent.com/640901/180842210-e0b64359-6448-4741-8492-4f798fc25a2d.jpg)
![Image3584599373362362796](https://user-images.githubusercontent.com/640901/180842328-6a6b7d73-edce-4b74-bc63-d95f41c6a456.jpg)
![Image4020208658315945542](https://user-images.githubusercontent.com/640901/180842392-e6c21906-5106-46b1-8f97-06da547c2141.jpg)
![Image7720743845251000893](https://user-images.githubusercontent.com/640901/180842276-be883e8b-8c2a-4b2f-9179-10debb4069fd.jpg)
![Image8392015631452969143](https://user-images.githubusercontent.com/640901/180842440-fe7ea56f-1064-4aac-9876-ae0a78adc38f.jpg)

Now we remove the lens. We replace it with a M12 threaded lens, so we do not need it any more. I'd suggest to keep it anyway, so be careful and do not scratch it. The lens can to screwed out by rotating it anti-clockwise. The Pi cam comes with a white "wheel" tool that lets you do that easily:

![Image7086595450478457419](https://user-images.githubusercontent.com/640901/180999828-3bc3d23d-fd8a-4793-a84f-c622cdba1b10.jpg)
![Image1114355237742376596](https://user-images.githubusercontent.com/640901/180843750-feb57896-40ae-4221-9e4e-ec96adbd4074.jpg)

You can also use a set of pliers to do that if you do not have the tool. If you have problems, you can also try a 3d printed tool: https://www.thingiverse.com/thing:4774511

![Image5513300407185744137](https://user-images.githubusercontent.com/640901/180843719-be409a55-7196-4ed8-8b8c-894c8ecbd53d.jpg)
![Image7964327414816687666](https://user-images.githubusercontent.com/640901/180843733-1b783cc8-4370-4c22-8dd9-911d575f3768.jpg)


**The camera sensor is now unprotected! Make sure you do not touch or even damage the sensor in the following steps!**

Then add the new piece of double-side sticky tape on the PCB. It should be the size of the white square on the PCB or little bit smaller (not larger!)

![Image1071784062018889570](https://user-images.githubusercontent.com/640901/180842570-add56926-4177-4282-80b0-1dff745da0ee.jpg)
![Image1258256931785081132](https://user-images.githubusercontent.com/640901/180842829-c3a44762-aaa8-4d50-a587-b97ef48d49b5.jpg)

Now we put the sensor back on the PCB. Our suggested way to do this:
* plug in the connector again (this will assure correct alignment)
* remove protective film from sticky tape
* press sensor onto sticky tape. Make sure the connector facing side makes contact with the sticky tape first, then the opposing side! This way it is ensured the cable is not stretched.
* press down the sensor enclosure firmly

![Image2897668538855766657](https://user-images.githubusercontent.com/640901/180844694-53553209-a367-41da-b33d-4db97dd0adb9.jpg)
![Image6757966938561853011](https://user-images.githubusercontent.com/640901/180844761-11b797d8-fa43-417e-886e-69c744fe3c33.jpg)
![Image992514592725236178](https://user-images.githubusercontent.com/640901/180844790-20ccd690-656a-4e5c-b850-6f3c1fd9b431.jpg)
![Image2851073561311163789](https://user-images.githubusercontent.com/640901/180844815-0c851713-9d77-4930-a2f4-6a5703aa79a5.jpg)

Finally, put the 3d printed lens holder over the sensor. There is a cutout for the cable, defining the orientation. The alignment is done by two M2.5 screws. For use in StereoNinja, the screws go into the camera holder. We suggest to attach it there immediately, as the lens holder also protects the sensor. For the same reason also screw in a M12 lens at all time.

![Image7550020075033378780](https://user-images.githubusercontent.com/640901/180845885-15688bfa-402b-4059-a8c4-aa786030a7e9.jpg)
![Image1754890696017754458](https://user-images.githubusercontent.com/640901/180845904-f6be9f2b-498f-4971-9a5d-ae9cc8e096e1.jpg)


