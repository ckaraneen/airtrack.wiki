1. **Clone this repo**
2. **Download and install** [**Arduino IDE**](https://www.arduino.cc/en/software)
3. **Upload** [**shield.ino**](https://github.com/ckarageorgkaneen/airtrack-pybpod/blob/master/airtrack/src/actuator/shield/shield.ino) to [**Arduino UNO**](https://github.com/ckarageorgkaneen/airtrack/wiki/Schematic)
4. **Download and install** [**Anaconda**](https://www.anaconda.com/download/) or [**Miniconda**](https://conda.io/miniconda.html)
5. **Create a virtual environment** with Python 3.6:

   ```bash
   conda create -n airtrack-env python=3.6
   ```
6. **Activate virtual environment**:

    ```bash
    conda activate airtrack-env
    ```
7. **Install airtrack** (will ask for password, may take a few minutes):

   ```bash
   ./scripts/install.sh
   ```
