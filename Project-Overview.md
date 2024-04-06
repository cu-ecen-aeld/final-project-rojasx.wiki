# Overview
For my final project I will use a Raspberry Pi to create a force measurement device that can be used as a rock climbing training tool, akin to a commercial product that exists by Tindeq called the [Progressor](https://tindeq.com/product/progressor/). The idea is to create a tension force sensor that attaches to a fixed point on one side, while the other side attaches to a [wooden climbing hold block](https://tensionclimbing.com/product/the-block-2/) (commonly used for training finger muscles and ligaments). The user pulls on the training block with as much force as possible for a fixed amount of time and repeats the process. The force sensor outputs serial data to the linux device, which will process the data and output the force reading to a smartphone display via bluetooth. If I have enough time, it would also be cool to make a kernel driver for the device (rather than just a userspace app).

# Target Build System
I plan to use Yocto for this project, mainly because this is likely the build system that will be used at my work.

# Hardware Platform
This project will be implemented on a Raspberry Pi 4 Model B. I own this RP4 so I will not need to borrow it from the department. This project will also require two additional pieces of hardware:
1. Tension/compression sensor, found [here](https://www.amazon.com/dp/B01F6IOWB8/?coliid=I1YESQTV2XMAF4&colid=237HDOCXTV3NE&ref_=list_c_wl_lv_ov_lig_dp_it&th=1). It outputs an analog signal in a standardized format.
2. A [sparkfun breakout board ](https://www.amazon.com/dp/B01K7Z02IW/?coliid=I2X79SF8LP35QG&colid=237HDOCXTV3NE&psc=1&ref_=list_c_wl_lv_ov_lig_dp_it) that is essentially an ADC made specifically for this type of load cell sensor. It outputs serial data but in an atypical format. The RP4 will have to handle this data acquisition and processing.












