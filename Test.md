# Test Object Detection

| ทดสอบประเภท   | ทดสอบโมเดล   | % เฉลี่ย ความแม่นยำ |
| :---: | :---: | :---: |
| Person        | YOLO V3       | 99.8 %        |
| Person        | RetinaNet     | 97.5 %        |
| Person        | YOLO TINY     | 85.6 %        |
| Cell Phone    | YOLO V3       | 78.2 %        |
| Cell Phone    | RRetinaNet    | 78.4 %        |
| Cell Phone    | YOLO TINY     | 0    %        |
| Bottle        | YOLO V3       | 81.6 %        |
| Bottle        | RetinaNet     | 73.9 %        |
| Bottle        | YOLO TINY     | 48.0 %        |
| Cup           | YOLO V3       | 87.8 %        |
| Cup           | RetinaNet     | 66.6%         |
| Cup           | YOLO TINY     | 78.4%         |
| Motorcycle    | YOLO V3       | 77.6%         |
| Motorcycle    | RetinaNet     | 97.5%         |
| Motorcycle    | YOLO TINY     | 60.6%         |
| Car           | YOLO V3       | 90.6%         |
| Car           | RetinaNet     | 90.3%         |
| Car           | YOLO TINY     | 67.8%         |

***

### ทดสอบ Person
ทดสอบ Person โมเดล YOLO V3
![](https://sv1.picz.in.th/images/2019/04/25/wBMtYf.png)
![](https://sv1.picz.in.th/images/2019/04/25/wBM1uq.png)
![](https://sv1.picz.in.th/images/2019/04/25/wBMKMz.png)
![](https://sv1.picz.in.th/images/2019/04/25/wBMOue.png)
![](https://sv1.picz.in.th/images/2019/04/25/wBMbMl.png)
จากการที่ได้ทดสอบ Person ในโมเดล YOLO V3 ได้ค่าเฉลี่ยความแม่นยำ 99.8%

ทดสอบ Person โมเดล RetinaNet
![](https://sv1.picz.in.th/images/2019/04/25/wBM2XQ.png)
![](https://sv1.picz.in.th/images/2019/04/25/wBM6Rn.png)
![](https://sv1.picz.in.th/images/2019/04/25/wBMn6g.png)
![](https://sv1.picz.in.th/images/2019/04/25/wBM8WW.png)
![](https://sv1.picz.in.th/images/2019/04/25/wBMH12.png)
จากการที่ได้ทดสอบ Person ในโมเดล RetinaNet ได้ค่าเฉลี่ยความแม่นยำ 97.5%

ทดสอบ Person โมเดล YOLO TINY
![](https://sv1.picz.in.th/images/2019/04/25/wBMIKz.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfWWeR.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfW7Ou.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfWzzI.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfWNnt.png)
จากการที่ได้ทดสอบ Person ในโมเดล YOLO TINY ได้ค่าเฉลี่ยความแม่นยำ 85.6%

สรุป จากการทดสอบ person ทั้ง 3 โมเดล พบว่าโมเดล YOLO V3 ทำการ Detect person ได้แม่นยำที่สุด

***

### ทดสอบ Cell Phone
ทดสอบ Cell Phone โมเดล YOLO V3
![](https://sv1.picz.in.th/images/2019/04/25/wfOdiy.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfO0uD.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfO7M9.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfOYwJ.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfOT60.png)
จากการที่ได้ทดสอบ Cell Phone ในโมเดล YOLO V3 ได้ค่าเฉลี่ยความแม่นยำ 78.2%

ทดสอบ Cell Phone โมเดล RetinaNet
![](https://sv1.picz.in.th/images/2019/04/25/wfOO1V.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfObAQ.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfOjeS.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfOrAJ.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfO8eb.png)
จากการที่ได้ทดสอบ Cell Phone ในโมเดล RetinaNet ได้ค่าเฉลี่ยความแม่นยำ 78.4%

ทดสอบ Cell Phone โมเดล YOLO TINY
![](https://sv1.picz.in.th/images/2019/04/25/wfOed0.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfOmKu.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfOyPZ.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfOFeI.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfOM3P.png)
จากการที่ได้ทดสอบ Cell Phone ในโมเดล YOLO TINY ได้ค่าเฉลี่ยความแม่นยำ 0%

เพราะ ในโมเดล YOLO TINY ไม่สามารถ Detec Cell Phone ได้ 

สรุป จากการทดสอบ Cell Phone ทั้ง 3 โมเดล พบว่าโมเดล RetinaNet ทำการ Detect Cell Phone ได้แม่นยำที่สุด

***
### ทดสอบ Bottle
ทดสอบ Bottle โมเดล YOLO V3
![](https://sv1.picz.in.th/images/2019/04/25/wfjvM0.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfjJwu.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfjeJI.png)
![](https://sv1.picz.in.th/images/2019/04/25/wflWYl.png)
![](https://sv1.picz.in.th/images/2019/04/25/wflY1N.png)
จากการที่ได้ทดสอบ Bottle ในโมเดล YOLO V3 ได้ค่าเฉลี่ยความแม่นยำ 81.6%

ทดสอบ Bottle โมเดล RetinaNet
![](https://sv1.picz.in.th/images/2019/04/25/wflsze.png)
![](https://sv1.picz.in.th/images/2019/04/25/wflCnk.png)
![](https://sv1.picz.in.th/images/2019/04/25/wflXbS.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfled1.png)
![](https://sv1.picz.in.th/images/2019/04/25/wflmKy.png)
จากการที่ได้ทดสอบ Bottle ในโมเดล RetinaNet ได้ค่าเฉลี่ยความแม่นยำ 73.9%

ทดสอบ Bottle โมเดล YOLO TINY
![](https://sv1.picz.in.th/images/2019/04/25/wfoGvI.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfoLBP.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfoeqt.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfoF7l.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfoIgk.png)
จากการที่ได้ทดสอบ Bottle ในโมเดล YOLO TINY ได้ค่าเฉลี่ยความแม่นยำ 48.0%

สรุป จากการทดสอบ Bottle ทั้ง 3 โมเดล พบว่าโมเดล YOLO V3 ทำการ Detect Bottle ได้แม่นยำที่สุด

***
### ทดสอบ Cup
ทดสอบ Cup โมเดล YOLO V3
![](https://sv1.picz.in.th/images/2019/04/25/wfPslN.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfP2vV.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfP87g.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfPHgW.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfPXF1.png)
จากการที่ได้ทดสอบ Cup ในโมเดล YOLO V3 ได้ค่าเฉลี่ยความแม่นยำ 87.8%

ทดสอบ Cup โมเดล RetinaNet
![](https://sv1.picz.in.th/images/2019/04/25/wfszfZ.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfsfSt.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfshge.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfskCl.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfs3Ik.png)
จากการที่ได้ทดสอบ Cup ในโมเดล RetinaNet ได้ค่าเฉลี่ยความแม่นยำ 66.6%

ทดสอบ Cup โมเดล YOLO TINY
![](https://sv1.picz.in.th/images/2019/04/25/wfs5oy.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfsbh9.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfslVb.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfsDYf.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfsPuq.png)
จากการที่ได้ทดสอบ Cup ในโมเดล YOLO TINY ได้ค่าเฉลี่ยความแม่นยำ 78.4%

สรุป จากการทดสอบ Cup ทั้ง 3 โมเดล พบว่าโมเดล YOLO V3 ทำการ Detect Cup ได้แม่นยำที่สุด

***
### ทดสอบ Motorcycle
ทดสอบ Motorcycle โมเดล YOLO V3
![](https://sv1.picz.in.th/images/2019/04/25/wfCwUQ.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfCXFl.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfCIgn.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfu459.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfukCa.png)
จากการที่ได้ทดสอบ Motorcycle ในโมเดล YOLO V3 ได้ค่าเฉลี่ยความแม่นยำ 77.6%

ทดสอบ Motorcycle โมเดล RetinaNet
![](https://sv1.picz.in.th/images/2019/04/25/wfuARS.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfuPun.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfusMg.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfuuD2.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfu6L1.png)
จากการที่ได้ทดสอบ Motorcycle ในโมเดล RetinaNet ได้ค่าเฉลี่ยความแม่นยำ 97.5%

ทดสอบ Motorcycle โมเดล YOLO TINY
![](https://sv1.picz.in.th/images/2019/04/25/wfuvMa.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfuLAz.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfueL8.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfuFO0.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfuIXu.png)
จากการที่ได้ทดสอบ Motorcycle ในโมเดล YOLO TINY ได้ค่าเฉลี่ยความแม่นยำ 60.6%

สรุป จากการทดสอบ Motorcycle ทั้ง 3 โมเดล พบว่าโมเดล RetinaNet ทำการ Detect Motorcycle ได้แม่นยำที่สุด

***
### ทดสอบ Car
ทดสอบ Car โมเดล YOLO V3
![](https://sv1.picz.in.th/images/2019/04/25/wfno2n.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfnDFg.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfnPtW.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfn2G1.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfnuBy.png)
จากการที่ได้ทดสอบ Car ในโมเดล YOLO V3 ได้ค่าเฉลี่ยความแม่นยำ 90.6%

ทดสอบ Car โมเดล RetinaNet
![](https://sv1.picz.in.th/images/2019/04/25/wfnMCP.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfr0te.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfr7ol.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfrSJk.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfrzfv.png)
จากการที่ได้ทดสอบ Car ในโมเดล RetinaNet ได้ค่าเฉลี่ยความแม่นยำ 90.3%

ทดสอบ Car โมเดล YOLO TINY
![](https://sv1.picz.in.th/images/2019/04/25/wfrtDW.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfrKh1.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfrZ5y.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfrxub.png)
![](https://sv1.picz.in.th/images/2019/04/25/wfr5Dq.png)
จากการที่ได้ทดสอบ Car ในโมเดล YOLO TINY ได้ค่าเฉลี่ยความแม่นยำ 67.8%

สรุป จากการทดสอบ Car ทั้ง 3 โมเดล พบว่าโมเดล YOLO V3 ทำการ Detect Car ได้แม่นยำที่สุด

***
สรุปผลการทดลอง ทั้ง 3 โมเดล มีผลสรุปว่า โมเดล YOLO V3 ทำการ Detect Opject ได้แม่นยำที่สุด แต่จะใช้เวลาในการ Detect ค่อนข้างที่จะช้ากว่าโมเดล
RetinaNet และ YOLO TINY ตามลำดับ