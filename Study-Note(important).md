**Study Note**  
1.共模电压Vin,cm越大，尾电流管漏端电压越大（ID1=gm1（Vin,cm-Vp）ID1不变，Vin,cm增大，则Vp增大），这样可使尾电流管更好的处于饱和区。  
2.共模电压Vin,cm（平均电压）也不是越大越好，越大则摆幅很小（Swing=VDD-Vin,cm），故Vin,cm大于Vth，一般取为800mv-900mv  
3.共模电压Vin,cm=VDD-（1/2）Ip * R  
4.管子模型：nch_lvt管特点：速度快，Vp大，尾电流管更加趋于饱和；nch管为普通管；nch_lvt_rf管：隔离好，噪声低，模型准  
5.电阻模型：rnpolywo型电阻，温度系数更好  
  