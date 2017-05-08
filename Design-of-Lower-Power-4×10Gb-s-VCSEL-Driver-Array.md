**Abstract:**  
Simulated results show that each channel works at 10Gb/s(12.5Gb/s max) under a supply voltage of **1.8 V**.The power dissipation of each channel is only **50mW**.**0.18um **CMOS technology.  
**Architecture of the VCSEL driver**     
![1](https://github.com/Darlinggzt/LDD/blob/master/VCSEL%20Driver.png)  
Fig.1  Block Diagram of VCSEL Driver  
The VCSEL Driver incorporates two pre-amplifier and main driver.The two pre-amplifiers are cascaded to best high frequency.   
There have been several traditional ways to reduce the impact of parasitic capacitance and to enhance the bandwidth of the pre-amplifier  
**1.Using source followers to enhance bangwidth**   
![2](https://github.com/Darlinggzt/LDD/blob/master/source%20following.png)   
Fig.2 source followers  
source followers are used as loads of the differential amplifiers. On the one hand, it **lowers the central voltage** of the output signals to a certain degree, on the other hand, it **reduces the output resistance of the previous stage** and thus enhances the bandwidth.   
**2. Using shunt-peaking to enhance bandwidth**  
![3](https://github.com/Darlinggzt/LDD/blob/master/Shunt-Peaking.png)  
Fig.3 Shunt-peaking  
is to connect a **passive inductance** in series with load resistance.  
![4](https://github.com/Darlinggzt/Image/blob/master/Analysis%20of%20passive%20inductor.png)  
Fig.4 Analysis of shunt-peaking  
**3.Cascading low load resistance amplifier to enhance bandwidth**  
![5](https://github.com/Darlinggzt/LDD/blob/master/Cascade.png)  
Fig.5 Cascading low load resistance amplifier  
Low load resistance can effectively enhance the bandwidth of the preamplifier. Although low load resistance reduces the voltage gain of each stage at the same time, it can be compensated by adding extra stages.  
**Reference**  
<https://github.com/Darlinggzt/Blog/blob/master/Design%20of%20Lower%20Power%204%C3%9710Gbs%20VCSEL%20Driver.pdf>
   
 
 