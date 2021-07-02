# Welcome to the Smart Scan wiki!
---------------------------------------------------------------------------------------------------------------------------------------------------------
![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/SmartScan_header.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------
* The Smart Scan project is a research project lead by Fontys-engineering together with Fontys Paramedische School. 
* The Smart Scan wiki contains of several pages for the use of the Smart Scan product. 

# General info
For the Smart Scan project are several materials and tools being used. This stuff is needed to continue this project.
* Fontys Mens en Techniek laptop bag (includes laptop, charger, mouse)
* Ascension 3D TrakStar boxxes (x 2)
* Ascension mid-range transmitter (x 1)
* NDI sensors (6 working sensors, 2 damaged)
* Two final gloves (one with 3 3d-printed fingers and one with 5 3d-printed fingers)
* Wooden foot models and prothesis foot models (FP1, FP2, FW1, FW2, FW3, FW4 and FR1, contact: g.lent@fontys.nl) 
* BNC cable with soldered button (AI purposes)
* USB cable for Ascension box (x 1, two needed for daisy chain)

# Project information Semester 7 2020-2021 - Position sensor focused (autumn 2020)
## Background info

For all people in the Netherlands, 57 % experience health issues with the feet, of which the majority can be treated in a paramedic way. The Smart Scan project, initiated by Fontys Paramedische Hogeschool, is a project to facilitate the orthopedist to analyse the shape of the patient’s foot and ankle to fabricate specialized ankle-foot-orteses or custom-made shoes to correct the pose of the foot. The way an orthopedist currently works is rather traditional and depends heavily on the expertise of the orthopedist. The Smart Scan project’s aim is to make the process explicit and validate the implicit knowledge of the expert and renew the measuring process by developing an input device (the Smart Scan) to record and visualize the actions the orthopaedist performs during the process such that the plaster cast can be replaced by a digital representation of the foot’s geometry.
## Scope of the project

The Smart Scan Project is divided into multiple work packages, from which the second one will be discussed in this document. Work Package 2 is concerned with gathering positioning information from the Smart Scan Glove and presenting it in the right form to a CAD software (FootMill). 

# Project information Semester 6 2020-2021 - Data processing focused (spring 2021)
## Background info and problem

At present, 20% of all orthopaedic footwear fails to meet the patient’s needs. The footwear is either used too little or not used at all. It is believed that this is a result of the clinician operating in a data-poor environment.

The current way of creating footwear is by applying plaster to the patient its foot and manipulating it into the desired shape while the plaster is drying. After the plaster has dried, the corrections of the orthopaedist are solidified, which can be scanned with for further analysis. The downside of this method is that the information of the original uncorrected foot cannot be derived from the cast and is thus inaccessible during consultation with colleagues. This makes it hard to share and learn these procedures, especially since a large part of the orthopaedist its manipulations are based on experience and intuition.
## Scope of the project

The aim of the Smart Scan project is to bring evidence-based medicine to the orthopaedic clinic. It tries to solve the earlier described issue by recording, as accurately as possible, the manipulation of the orthopaedist during diagnosis. Since all the recorded motion tracking data will be digital, it can benefit from the already existing advantages that this medium brings. This includes easier sharing and more in-depth analysis. It may also be possible to derive both the uncorrected foot and manipulated foot of the patient from this data, which leads into the main research question for this minor:

‘How can we measure and determine if recorded points are on or off the surface of the foot and whether the points on the foot are manipulations by the orthopaedist or not?’

To answer this question, the project group has been divided into three separate modules:
* The glove part, which is responsible for making sure the sensors from which the position is measured, are fixed to the hand of the orthopaedist. This makes sure the measurements are accurate and reproducible, allowing for more detailed analysis later.
* The software part, which is responsible for acquiring and storing sensor data as well as filtering and exporting the data. It is the “bridge” towards other professional software, such as computer-aided design (CAD) applications or analysis programs.
* The artificial intelligence part, which is responsible for classifying the position data in the three earlier mentioned categories. By having an accurate separation between these classes, the original uncorrected foot as well as the manipulated foot can be extracted.
