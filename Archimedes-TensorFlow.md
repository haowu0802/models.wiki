This PoC intends to recognize a historical figure from a set of images.

* The historical figure - `Archimedes` is widely searched and has plenty of stock images across the web.

* The sample images are images that in different ways, contain the historical figure to be recognized.
---

With `TensorFlow` (model version `official`) `Inception-v3` model, raw images are recognized mostly toward the object they contain, failing to recognized the historical figure as intended.

To achieve better results, the following approaches may be investigated:
* pre-process the raw image to emphasize the category (characteristic) of that the image represents. see: [Preprocessing Technique for Face Recognition Applications under Varying Illumination Conditions](https://globaljournals.org/GJCST_Volume12/2-Preprocessing-Technique-for-Face-Recognition.pdf)
* train the model with scrapped images (raw and/or pre-processed) from the web according to keywords as category/characteristic, see: [TensorFlow - Image Retraining](https://www.tensorflow.org/tutorials/image_retraining)
* try model version `research` of TensorFlow, see: [TensorFlow - Research Model](https://github.com/tensorflow/models/tree/master/research)
---
[[https://github.com/haowu0802/models/blob/poc/sample_img/draw_name.jpg|alt=draw_name.jpg]]
draw_name.jpg
```
book jacket, dust cover, dust jacket, dust wrapper (score = 0.73382)
comic book (score = 0.04741)
jigsaw puzzle (score = 0.02087)
packet (score = 0.01366)
face powder (score = 0.00835)
```
---
[[https://github.com/haowu0802/models/blob/poc/sample_img/bath.jpg|alt=bath.jpg]]
bath.jpg
```
fountain (score = 0.19444)
pedestal, plinth, footstall (score = 0.19034)
tub, vat (score = 0.08936)
altar (score = 0.03494)
bathtub, bathing tub, bath, tub (score = 0.02874)
```
---
[[https://github.com/haowu0802/models/blob/poc/sample_img/sculpture.png|alt=sculpture.png]]
sculpture.png
```
pickelhaube (score = 0.32338)
book jacket, dust cover, dust jacket, dust wrapper (score = 0.17883)
military uniform (score = 0.01921)
bulletproof vest (score = 0.01071)
mask (score = 0.01059)
```
---
[[https://github.com/haowu0802/models/blob/poc/sample_img/painting.jpg|alt=painting.jpg]]
painting.jpg
```
neck brace (score = 0.16558)
wig (score = 0.07902)
mask (score = 0.02045)
microphone, mike (score = 0.01638)
book jacket, dust cover, dust jacket, dust wrapper (score = 0.01423)
```
---
[[https://github.com/haowu0802/models/blob/poc/sample_img/paiting_text.jpg|alt=paiting_text.jpg]]
paiting_text.jpg
```
web site, website, internet site, site (score = 0.55574)
book jacket, dust cover, dust jacket, dust wrapper (score = 0.09040)
comic book (score = 0.08423)
panpipe, pandean pipe, syrinx (score = 0.00978)
sax, saxophone (score = 0.00894)
```