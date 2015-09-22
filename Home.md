Welcome
===================
If you notice any bugs, unusual behavior, or have a new idea for a feature, please submit an [**Issue**](https://bitbucket.org/rescuedb/dictionary/issues?status=new&status=open "issues") message.

----------

Timing
---------------------
Several variables are collected at multiple time-points. 

Pre-ECMO
: The latest available datapoint taken after index hospital admission but before ECMO cannulation.

During ECMO
: The latest available databpoint taken after ECMO cannulation but before ECMO decannulation.

Post-ECMO
: The latest available datapoint  taken after ECMO decannulation but before index hospital discharge.

0 h
: The first available datapoint taken immediately after ECMO cannulation but not later than 1 hour past this.

4h
: The datapoint closest to 4 hrs after ECMO cannulation, but not more than 2 hrs before or afterwards.

24h
: The datapoint closest to 24 hrs after ECMO cannulation, but not more than 12 hrs before or afterward.

48h
: The datapoint closest to 24 hrs after the *24h version* of the same datapoint type (+/- 12 hrs). 
> **Note**: 
> Normally, this is 48 hrs after ECMO cannulation but consider this unique scenario: data for lab x is available at 0h, 35h, 40h, and 59h after cannulation. 35h is selected for *24h lab x*. Even though 40 is closer than 59 is to 48 hrs, with a difference of 8h vs 11h respectively, acquiring data only 5 hrs apart isn't useful. That is why we'd rather have datapoints 24 h apart, than  data that is exactly x hrs after ECMO cannulation.

72h
: The datapoint closest to 24hrs after the *48h version* of the same datapoint type (+/- 12 hrs).

>**Note:**
		If the patient dies before any of these timepoints are reached, then just leave those timepoints blank. pending issue #1
		