# การพัฒนาระบบ 
ในส่วนของการพัฒนาระบบนั้นเราได้ใช้ TensorflowและImageAiในการทำงานของระบบ
โดยเราใช้model ทั้งหมด 3ตัว ที่ใช้ในการdetecคือ  RetinaNet,YOLOv3 และ TinyYOLOv3 เข้ามาช่วยในการเปรียบเทียบ
โดยขั้นตอนแรกเราได้ศึกษาเกี่ยวกับการตรวจจับวัตถุจากภาพที่ดึงเข้ามาและส่งค่าออกมาว่ามีวัตถุอะไรบ้าง
เราได้ผลลัพธ์ออกมาดังนี้ :

`from imageai.Detection import ObjectDetection`
`import os`

`execution_path = os.getcwd()`


`detector = ObjectDetection()`
`detector.setModelTypeAsYOLOv3()`
`detector.setModelPath( os.path.join(execution_path , "yolo.h5"))`
`detector.loadModel()`


`detections = detector.detectObjectsFromImage(input_image=os.path.join(execution_path , "111.jpg"), output_image_path=os.path.join(execution_path , "111111.jpg"), minimum_percentage_probability=30)`



![](https://img.live/images/2019/04/16/Capture2.png)
หลังจากนั้นเราได้ทำการศึกษาเพิ่มเติ่มเกี่ยวกับการตรวจจับวัตถุเฉพาะอย่างหรือบางชนิดหลังจากได้ทำการศึกษาที่ให้เราสามารถกำหนด
ได้ว่าจะตรวจจับเฉพาะอะไรหรือสิ่งใด ผลลัพธ์ได้ออกมาดังนี้
![](https://www.img.in.th/images/54318c10f3d6433a63de3c8414149715.jpg)
จากการศึกษาทำให้เราทราบว่า เราสามารถควบคุมการตรวจจับชนิดของวัตถุได้
จากการที่เราได้ศึกษาOpen-Cvทำให้เราได้ทราบว่าเราสามารถดึงภาพจากwebcamมาใช้ในการตรวจจับได้โดยตรงแทนการดึงรูปจากในเครื่องมาใช้
ซึ่งนั้นทำให้เราสามารถตรวจจับได้แบบเรียลไทม์และทำให้เราสามารถตั้งเงื่อนไขต่างๆให้ระบบได้
![](https://www.img.in.th/images/f47f6b09cf103768b6cad14a1f3bec92.jpg)
