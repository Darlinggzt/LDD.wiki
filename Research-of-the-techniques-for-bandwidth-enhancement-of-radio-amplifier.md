**Abstract:**  
The Optical receiver's LA is a main amplifier which has the gain is 40-50dB,in order to restrain the nosie that from the back circuit.It corporates N amplifiers and DC-offset.and the structure includes inverse scaling(反比例级联)、inductor shunt-peaking and so on.  
![1](https://github.com/Darlinggzt/LDD/blob/master/LA_Structure.png)   
Fig.1 LA_Structure  
**1.Inverse Scaling**    
![2](https://github.com/Darlinggzt/LDD/blob/master/Inverse_scaling.png)  
Fig.2 Inverse scaling structure  
BW * Gain = gm/Ctot  
gm是差分放大管的跨导,Ctot为该级的所有负载电容之和,包括输出电容Co,互连线电容Cw和下一级的输入电容Ci。如果每一级的NMOS管的宽度和电流源都按相同的比例变化,gm,Co和Ci也都按相同的比例变化,这样BW×Gain值其实没有改变。如果设计时,按一定的倍数逐级减小放大单元MOS管的尺寸,这样每级放大单元所带的负载电容都相对减小,从而扩展了带宽,这就是所谓的反比例级联技术。  
**Advantage:**只适用于输入电容比较大,而输出负载电容较小的情况下。反比例级联技术的优点是在不降低噪声性能的情况下,功耗只有原来的50%。  
**2.Inductor shunt-peaking**  
**2.1 CS amplifier**  
![3](https://github.com/Darlinggzt/LDD/blob/master/CS.png)  
Fig.3 CS  
![4](https://github.com/Darlinggzt/LDD/blob/master/small%20sigal%20of%20CS.png)   
Fig.4 Small sigal of CS  
**Vout/Vin(w)=gmR/(1+jwRC)**        
**2.2 Passive Inductor Amplifier**  
![5](https://github.com/Darlinggzt/LDD/blob/master/passive%20inductor.png)  
Fig.5 Passive inductor amplifier  
![6](https://github.com/Darlinggzt/LDD/blob/master/small%20sigal%20of%20passive%20inductor.png)  
Fig.6 Small sigal of passive inductor  
**Vout/Vin(w)=(gm(R+jwL))/(1+jwRC-w2LC)**  
**由于负载电阻串联了一个电感多了一个极点和零点。由该电感引入一个零点,来消除了极点的影响,从而增大了带宽。**  
 