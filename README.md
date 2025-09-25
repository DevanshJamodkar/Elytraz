# Elytraz – Crazyflie Drone Development

**Elytraz** is a project built on top of the [Crazyflie](https://www.bitcraze.io/crazyflie/) ecosystem.  
It leverages the **Crazyflie Python Libraries** (`crazyflie-lib-python`) and **Client Tools** (`crazyflie-clients-python`) to explore drone control, swarm experiments, and custom applications.  

🚧 **Note:** This project is still under development.  

---

## 🙌 Thanks & Credits

A huge **thank you** to the amazing [Bitcraze Team](https://www.bitcraze.io/) ❤️ for developing Crazyflie and making drone research accessible.  
This project would not be possible without their work.  

Official Bitcraze documentation:  
👉 [Crazyflie Documentation](https://www.bitcraze.io/documentation/)  
👉 [Getting Started Guide](https://www.bitcraze.io/getting-started-with-crazyflie-2-1/)  
👉 [GitHub – Bitcraze Projects](https://github.com/bitcraze)  

---

## 📦 Included Submodules

This repository includes:  
- `crazyflie-lib-python` – Core Python API to interface with Crazyflie drones  
- `crazyflie-clients-python` – GUI and command-line clients for testing and controlling drones  

---

## 🚀 Getting Started

### 1. Clone Repository with Submodules
```bash
git clone --recurse-submodules https://github.com/DevanshJamodkar/Elytraz.git
cd Elytraz
```
## If already cloned without submodules:
```bash
git submodule update --init --recursive
```
##Install Dependencies
Make sure you have Python 3.8+ installed. Then install dependencies:
```bash
pip install -e crazyflie-lib-python
pip install -e crazyflie-clients-python
```

## Connect to Your Crazyflie
Power on your Crazyflie drone.
Connect via USB Radio (Crazyradio PA) or Bluetooth LE.
Use the client or Python scripts to control the drone.
git clone --recurse-submodules https://github.com/DevanshJamodkar/Elytraz.git
cd Elytraz
