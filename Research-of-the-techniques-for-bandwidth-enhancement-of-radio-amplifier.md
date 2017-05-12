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
**2.3 Example**  
![7](https://github.com/Darlinggzt/LDD/blob/master/LA_Stage1.png)  
Fig.7 LA_stage1  
![8](https://github.com/Darlinggzt/LDD/blob/master/LA_Stage2.png)  
Fig.8 LA_stage2  
第一级的上拉电阻是:424ohm,差分管w/l:10u/60n电流镜尾管:400u/300n;第二级的上拉电阻是:212ohm,差分管w/l:20u/60n,电流镜尾管:800u/300n
你可以看到第二级的尾电流是第一级的1倍，差分管w/l也是1倍，上拉电阻是 1/2
这样都成比例，好处是：  
**1、尾电流是一倍，但是电阻是1/2，这样直流点 （共模电平）每一级别都相同**  
**2、上拉电阻变成1/2，但是 差分管的w/l 是原来1倍，这样每一级的增益也基本相同（大概）**  
**3、级数越往后，一般来说越是尾电流增大，上拉电阻减小，差分管的w/l增大。 这样一来越往后面的级带宽越高（因为电阻越小），驱动能力越强。 这也是需要的，因为越往后面，下一级的差分管w/l也越大，也需要越强的驱动能力.**  
每一级的尾电流分别是1.8 mA, 3.6 mA，每一级的增益大概都是2  
**2.4 Active inductor of LA **  
![9](https://github.com/Darlinggzt/LDD/blob/master/active%20inductor.png)  
Fig.9 Active inductor  
![10](https://github.com/Darlinggzt/LDD/blob/master/small%20sigal%20of%20active%20inductor.png)  
Fig.10 small sigal of active inductor  
**Zx=Vx/Ix=(1+sRCgs)/gm=1/gm+s(RCgs/gm)**    
![11](https://github.com/Darlinggzt/LDD/blob/master/active%20inductor%20of%20LA.png)    
Fig.11 active inductor of LA    
有源电感的缺点是使用NMOS管而引入的噪声和NMOS管的阈值电压引起的压降,而MOS管体效应会使该压降变得更严重。这样
就限制了输出信号的摆幅,这个问题可以通过使用**双电源或在电路中增加一个升压电路**来实现。 