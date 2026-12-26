# Gazebo Dünya Dosyası Raporu

## Başlatma Komutu

cd ~/PX4-Autopilot
make px4_sitl gz_x500


## `default.sdf` Dosyasından Örnekler

### 1. World 
<world name="default">


### 2. Model 
<model name="ground_plane">


### 3. Pose 

<pose>0 0 0 0 -0 0</pose>

*(Konum: x=0, y=0, z=0 | Yönelim: roll=0, pitch=0, yaw=0)*

**Ek Pose Örneği (`runway` - Satır 68):**
<pose degrees="true">-29 545 0.05 0 0 363</pose>


## Ekran Görüntüleri
* **`sahne.png`**: Gazebo dünya sahnesi 
* **`sahne_qgc.jpg`**: QGroundControl bağlantılı simülasyon görünümü
