[Back](https://github.com/igheyas/PythonTutorial/wiki/SciPy-Tutorial_New)


Source: https://www.w3schools.com/python/scipy/scipy_constants.php


<img width="1624" height="830" alt="image" src="https://github.com/user-attachments/assets/269f20db-5ab6-49cb-8504-a73a90a157d1" />

<img width="772" height="224" alt="image" src="https://github.com/user-attachments/assets/016640f1-e112-4eec-9657-99dd6737b2f3" />

```python
from scipy import constants

print(constants.pi)
```

<img width="894" height="238" alt="image" src="https://github.com/user-attachments/assets/5b73cf18-2abf-4e6e-8164-bd9f504eabdf" />

<img width="1516" height="508" alt="image" src="https://github.com/user-attachments/assets/220a3b60-1cdf-4296-8520-fb8a7e48817e" />

```python
from scipy import constants

print(dir(constants))
```
<img width="2610" height="276" alt="image" src="https://github.com/user-attachments/assets/146846a1-7803-434e-9239-1df21af3ba92" />
<img width="1096" height="984" alt="image" src="https://github.com/user-attachments/assets/a3d7f923-8a8f-43e4-b75e-f647b32b6494" />
<img width="1496" height="420" alt="image" src="https://github.com/user-attachments/assets/b927e06e-1042-4687-aed1-300954c792a5" />

```python
from scipy import constants

print(constants.yotta)    #1e+24
print(constants.zetta)    #1e+21
print(constants.exa)      #1e+18
print(constants.peta)     #1000000000000000.0
print(constants.tera)     #1000000000000.0
print(constants.giga)     #1000000000.0
print(constants.mega)     #1000000.0
print(constants.kilo)     #1000.0
print(constants.hecto)    #100.0
print(constants.deka)     #10.0
print(constants.deci)     #0.1
print(constants.centi)    #0.01
print(constants.milli)    #0.001
print(constants.micro)    #1e-06
print(constants.nano)     #1e-09
print(constants.pico)     #1e-12
print(constants.femto)    #1e-15
print(constants.atto)     #1e-18
print(constants.zepto)    #1e-21

```
<img width="1156" height="1180" alt="image" src="https://github.com/user-attachments/assets/7cf3edda-9023-4314-a8f8-e3912eaac5ca" />

<img width="1056" height="430" alt="image" src="https://github.com/user-attachments/assets/796f4670-f6aa-4571-be8f-9af7f95021bc" />

```python
from scipy import constants

print(constants.kibi)    #1024
print(constants.mebi)    #1048576
print(constants.gibi)    #1073741824
print(constants.tebi)    #1099511627776
print(constants.pebi)    #1125899906842624
print(constants.exbi)    #1152921504606846976
print(constants.zebi)    #1180591620717411303424
print(constants.yobi)    #1208925819614629174706176
```
<img width="1070" height="816" alt="image" src="https://github.com/user-attachments/assets/6d2dc0b1-ac94-4c6a-9117-d64b5f1a7119" />

<img width="1020" height="410" alt="image" src="https://github.com/user-attachments/assets/a69bd8d0-2fee-470c-9fed-227fe5eee470" />

```python
from scipy import constants

print(constants.gram)        #0.001
print(constants.metric_ton)  #1000.0
print(constants.grain)       #6.479891e-05
print(constants.lb)          #0.45359236999999997
print(constants.pound)       #0.45359236999999997
print(constants.oz)          #0.028349523124999998
print(constants.ounce)       #0.028349523124999998
print(constants.stone)       #6.3502931799999995
print(constants.long_ton)    #1016.0469088
print(constants.short_ton)   #907.1847399999999
print(constants.troy_ounce)  #0.031103476799999998
print(constants.troy_pound)  #0.37324172159999996
print(constants.carat)       #0.0002
print(constants.atomic_mass) #1.66053904e-27
print(constants.m_u)         #1.66053904e-27
print(constants.u)           #1.66053904e-27
```
<img width="1180" height="1182" alt="image" src="https://github.com/user-attachments/assets/1a7d0673-b198-466c-a3a0-0dfd17291f58" />

<img width="1328" height="396" alt="image" src="https://github.com/user-attachments/assets/d6cb9dc3-d7f3-4521-8281-83c56fe670c1" />

```python
from scipy import constants

print(constants.degree)     #0.017453292519943295
print(constants.arcmin)     #0.0002908882086657216
print(constants.arcminute)  #0.0002908882086657216
print(constants.arcsec)     #4.84813681109536e-06
print(constants.arcsecond)  #4.84813681109536e-06
```
<img width="1280" height="556" alt="image" src="https://github.com/user-attachments/assets/d65b3221-4367-4fb5-aed3-d5fd64a7b11f" />

<img width="1158" height="398" alt="image" src="https://github.com/user-attachments/assets/95a06fc4-6e3c-4dca-b40d-315abbbf5c26" />

```python
from scipy import constants

print(constants.minute)      #60.0
print(constants.hour)        #3600.0
print(constants.day)         #86400.0
print(constants.week)        #604800.0
print(constants.year)        #31536000.0
print(constants.Julian_year) #31557600.0
```

<img width="1208" height="642" alt="image" src="https://github.com/user-attachments/assets/3298d478-ed62-4707-a6d6-9ef05a834a69" />

<img width="1210" height="406" alt="image" src="https://github.com/user-attachments/assets/7d372e27-9b6f-45b5-8f48-aea39be76606" />

```python
from scipy import constants

print(constants.inch)              #0.0254
print(constants.foot)              #0.30479999999999996
print(constants.yard)              #0.9143999999999999
print(constants.mile)              #1609.3439999999998
print(constants.mil)               #2.5399999999999997e-05
print(constants.pt)                #0.00035277777777777776
print(constants.point)             #0.00035277777777777776
print(constants.survey_foot)       #0.3048006096012192
print(constants.survey_mile)       #1609.3472186944373
print(constants.nautical_mile)     #1852.0
print(constants.fermi)             #1e-15
print(constants.angstrom)          #1e-10
print(constants.micron)            #1e-06
print(constants.au)                #149597870691.0
print(constants.astronomical_unit) #149597870691.0
print(constants.light_year)        #9460730472580800.0
print(constants.parsec)         

```

<img width="1260" height="390" alt="image" src="https://github.com/user-attachments/assets/7f082355-67ab-4570-9eb0-7676c963af58" />

```python
from scipy import constants

print(constants.atm)         #101325.0
print(constants.atmosphere)  #101325.0
print(constants.bar)         #100000.0
print(constants.torr)        #133.32236842105263
print(constants.mmHg)        #133.32236842105263
print(constants.psi)         #6894.757293168361
```
<img width="1374" height="414" alt="image" src="https://github.com/user-attachments/assets/8e84180d-52f8-4d34-af1a-fd3a40652a3c" />

```python
from scipy import constants

print(constants.hectare) #10000.0
print(constants.acre)    #4046.8564223999992
```

<img width="1392" height="278" alt="image" src="https://github.com/user-attachments/assets/776b511c-f3f8-4603-82e2-64d7d439484f" />

```python
from scipy import constants

print(constants.liter)            #0.001
print(constants.litre)            #0.001
print(constants.gallon)           #0.0037854117839999997
print(constants.gallon_US)        #0.0037854117839999997
print(constants.gallon_imp)       #0.00454609
print(constants.fluid_ounce)      #2.9573529562499998e-05
print(constants.fluid_ounce_US)   #2.9573529562499998e-05
print(constants.fluid_ounce_imp)  #2.84130625e-05
print(constants.barrel)           #0.15898729492799998
print(constants.bbl)              #0.15898729492799998

```