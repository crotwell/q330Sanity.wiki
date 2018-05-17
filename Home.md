The output is divided into two parts, sanity test results and SIS logger configuration report.

Sanity tests are divided into 3 sections based on the structure of the Q330 config file: 
[channel](https://github.com/crotwell/q330Sanity/tree/master/q330Sanity/channelTest), 
[token](https://github.com/crotwell/q330Sanity/tree/master/q330Sanity/tokenTest) 
and [global](https://github.com/crotwell/q330Sanity/tree/master/q330Sanity/globalTest).
Each test is supposed to be small and test for a single mistake. These are not meant to be tests of absolute correctness, but rather reflect my bias about how a Q330 should be set up. Feel free to ignore or disable (someday) any tests you don't like.

Channel tests are a single data channel concept. For example, the location code must not be space-space. Token tests work on an entire Q330 token (data port) at a time. And global tests operate on the entire config file.

The SIS logger configuration report outputs information pulled from the xml config file regardless of whether tests passed or not. It is laid out approximately according to how the SIS "Configure for Single Site Operation" so it is easier to put values in the correct spots. Some values, such as azimuth and dips, are just guesses based on channel codes, but if the orientation is "standard" these should be ok (hopefully). This is not intended to replace a thinking human, as mapping the Q330 configuration file to what SIS needs is probably not possible as the sensor is unknown, channels may be generated but not archived, as well as this stuff is complex and this code may not accurately process the xml. I readily admit to not really knowing what I am doing, which is exactly why I wrote this!!!



An example output, based on a q330 comfig file with some problems and lots of channels to show what the options are looks like:
```
----------- Sanity Tests -----------
threeCompLocCode.py:  tokens1: False Expected one loc code for board A but found 3: {'00', '01', '  '}
locCodeBlank.py:  tokens1: False "  "."VEP" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."VEC" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."VEA" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."VKI" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."VCO" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."VMU" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."VMW" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."VMV" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."LCQ" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."LCE" loc code "  " is space-space
locCodeBlank.py:  tokens1: False "  "."VFP" loc code "  " is space-space
orientationCode.py:  tokens1: False "01"."LHE" chan comes from q330 '1' but not in ['Z', 'U'] 
threeCompLocCode.py:  tokens2: False Expected one loc code for board A but found 3: {'00', '01', '  '}
locCodeBlank.py:  tokens2: False "  "."VEP" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."VEC" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."VEA" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."VKI" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."VCO" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."VMU" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."VMW" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."VMV" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."LCQ" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."LCE" loc code "  " is space-space
locCodeBlank.py:  tokens2: False "  "."VFP" loc code "  " is space-space
orientationCode.py:  tokens2: False "01"."LHE" chan comes from q330 '1' but not in ['Z', 'U'] 
threeCompLocCode.py:  tokens4: False Expected one loc code for board A but found 2: {'00', '  '}
locCodeBlank.py:  tokens4: False "  "."VEP" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."VEC" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."VEA" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."VKI" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."VCO" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."VMU" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."VMW" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."VMV" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."LCQ" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."LCE" loc code "  " is space-space
locCodeBlank.py:  tokens4: False "  "."VFP" loc code "  " is space-space


----------- SIS Logger Configuration (3083.xml)-----------
Install time: 2018-05-14 10:25:24 +00:00

------------ Data --------------------------
pin chan loc az   dip     sps disabled
--------------------------------------------
  1 HHZ  00    0   -90  100.0         
  1 LHZ  00    0   -90    1.0         
  1 LHE  01   90     0    1.0 disabled
  2 HH1  00    0     0  100.0         
  2 LH1  00    0     0    1.0         
  3 HH2  00   90     0  100.0         
  3 LH2  00   90     0    1.0         
  4 VMU      330 -54.7    0.1         
  5 VMW       90 -54.7    0.1         
  6 VMV      210 -54.7    0.1         
  7 HHZ  01    0   -90  100.0 disabled
  7 LHZ  01    0   -90    1.0 disabled
  8 HHN  01    0     0  100.0 disabled
  8 LHN  01    0     0    1.0 disabled
  9 HHE  01   90     0  100.0 disabled

------------ SOH -------------------------------------------
component                      chan loc   sps disabled
------------------------------------------------------------
SYSTEMVOLTAGE                  VEP       0.1         
SYSTEMCURRENT                  VEC       0.1         
GPSANTENNACURRENT              VEA       0.1         
SYSTEMTEMPERATURE              VKI       0.1         
VOLTAGECONTROLLEDOSCILLATOR    VCO       0.1         
CLOCKQUALITY                   LCQ       1.0         
CLOCKPHASE                     LCE       1.0         
PACKETBUFFERUSAGE              VFP       0.1         
LOG                            LOG         0         
CLOCKSTATUS                    ACE         0         
OCF                            OCF         0         

Net: "CO"
Station code: "SUMMV"

```

