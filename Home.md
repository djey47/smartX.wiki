Welcome to the smartX wiki!

This page tries to explain what do values reported by ESXI services mean.

# Brand acronyms
* **DT**: Toshiba
* **HDS**: HGST
* **SSD**: Generic SSD
* **ST**: Seagate Technology
* **WD**: Western Digital

# Fighting with SMART values
* **[9] Drive temperature**
  * Seagate: given value unit seems to be celsius. Easy!
  * Western Digital: 107 equals to 40°C according to observations:
    * Celsius = value * 40 / 107
