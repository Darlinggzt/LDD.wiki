**Abstract:**  
The Optical receiver's LA is a main amplifier which has the gain is 40-50dB,in order to restrain the nosie that from the back circuit.It corporates N amplifiers and DC-offset.and the structure includes inverse scaling(反比例级联)、inductor shunt-peaking、capacitance shunt-peaking and so on.  
![1](https://github.com/Darlinggzt/LDD/blob/master/LA%20Structure.png)  
Fig.1 LA_Structure  
**1.Inverse Scaling**    
![2](https://github.com/Darlinggzt/LDD/blob/master/Inverse_scaling.png)  
Fig.2 Inverse scaling structure  
BW * Gain = gm/Ctot  
gm是差分放大管的跨导,Ctot为该级的所有负载电容之和,包括输出电容Co,互连线电容Cw和下一级的输入电容Ci。如果每一级的NMOS管的宽度和电流源都按相同的比例变化,gm,Co和Ci也都按相同的比例变化,这样BW×Gain值其实没有改变。如果设计时,按一定的倍数逐级减小放大单元 MOS 管的尺寸, 这样每级放大单元所带的负载电容都相对减小,从而扩展了带宽,这就是所谓的反比例级联技术。  
  