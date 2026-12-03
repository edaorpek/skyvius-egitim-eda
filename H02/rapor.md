## Bileşen Türleri
*Pixhawk:Uçuş Kartı(Donanım)
*PX4/ArduPilot:otopilot yazılımıdır
*MAVLink:mesajlaşma dili(protokol)
*MAVSDK:kütüphane
## Uçuş Modları
*PX4-Position:Bu mod motorlar yardımı ile eski konumunda kalmaya çalışarak havadaki konumunu korur.
*ArduPilot-Loiter:İHA'nın mevcut yatay koordinatını,yönünü,yüksekliğini korur.
kullanılan konum ve sensör bilgileri:
-Yatay konum ve Hız(X-Y);GPS
-Dikey konum/İrtifa(Z);Barometre,GPS
-Yönelim ve İvme:IMU(Jireskop+ivmeölçer),Pusula(manyometre)
#Aralarındaki fark:
Position Mode sabit kanatta düz rotada irtifa ve konumunu koruyarak uçuşa devam eder;Loiter Modunda ise atanan koordinat etrafında belirlenen yarı çapta dönerek tur atar.
https://ardupilot.org/copter/docs/loiter-mode.html#loiter-mode
https://docs.px4.io/main/en/flight_modes_mc/position