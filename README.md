> **ይህ የ[«Open Science for Water Resources»](https://github.com/OpenClimateScience/M3-Open-Science-for-Water-Resources) ሞጁል የአማርኛ ትርጉም ነው።** *This is the Amharic translation of the [Open Science for Water Resources](https://github.com/OpenClimateScience/M3-Open-Science-for-Water-Resources) module.*

[![DOI](https://zenodo.org/badge/867199973.svg)](https://doi.org/10.5281/zenodo.16896539)


M3: ክፍት ሳይንስ ለውሃ ሀብት
====================================

> የውሃን መጠንና አቅርቦት በቁጥር ለመለካት ምን ዓይነት መሣሪያዎችና የመረጃ ስብስቦች ይገኛሉ?

የ[ክፍት የአየር ንብረት ሳይንስ ሥርዓተ ትምህርታችን](https://openclimatescience.github.io/am/curriculum) ሦስተኛው ሞጁል፣ የውሃ ሀብትን እንደ ጭብጥ ምሳሌ በመጠቀም ሊደገም የሚችል (reproducible) የኮምፒውተር ሳይንስ ፕሮጀክትን እንዴት መጀመር እንደሚቻል ያሳያል። **ይህን ሞጁል ሲያጠናቅቁ፦**

- የየብስ የውሃ ዑደትን ዋና ዋና ፍሰቶችና ክምችቶች መግለጽ፤
- በርቀት ዳሰሳ (remote sensing) የተገኙ ወይም በሞዴል የተሰሉ የውሃ ክምችት መዛባት (anomaly)፣ የትነትና የዕፅዋት ትንፋሽ (evapotranspiration) እና የአፈር እርጥበት (soil moisture) መረጃዎችን ከየት ማግኘት እንደሚቻል ማወቅ፤
- የውሃ ሚዛን (water budget) ማስላት ይችላሉ።


ማውጫ
--------------

1. [የምርምር ሶፍትዌር አካባቢ መፍጠር](https://github.com/OpenClimateScience/M3-Open-Science-for-Water-Resources-AM/blob/main/notebooks/01_Creating_a_Research_Software_Environment_AM.ipynb)
2. [ዓለም አቀፍ የዝናብ የመረጃ ኪዩብ (data cube) መተንተን](https://github.com/OpenClimateScience/M3-Open-Science-for-Water-Resources-AM/blob/main/notebooks/02_Analyzing_a_Global_Precipitation_Data_Cube_AM.ipynb)
3. [በምርምር ኮድ ላይ የሚደረጉ ለውጦችን መከታተል](https://github.com/OpenClimateScience/M3-Open-Science-for-Water-Resources-AM/blob/main/notebooks/03_Tracking_Changes_to_Research_Code_AM.ipynb)
4. [በተፋሰስ ደረጃ የውሃ ሚዛን ማዘጋጀት](https://github.com/OpenClimateScience/M3-Open-Science-for-Water-Resources-AM/blob/main/notebooks/04_Creating_a_Basin-Scale_Water_Budget_AM.ipynb)
5. [የውሃ ሚዛን የሥራ ሂደታችንን መሰነድ](https://github.com/OpenClimateScience/M3-Open-Science-for-Water-Resources-AM/blob/main/notebooks/05_Documenting_our_Water_Budget_Workflow_AM.ipynb)


ለመጀመር
---------------

[የመጫኛ መመሪያችንን እዚህ ይመልከቱ።](https://github.com/OpenClimateScience/M1-Open-Climate-Data-AM/blob/main/HOW_TO_INSTALL.md)

በዚህ ሪፖዚተሪ ውስጥ ያሉትን ኖትቡኮች [Github Codespaces](https://docs.github.com/en/codespaces/overview)ን በመጠቀም ወይም [በVSCode Dev Container](https://code.visualstudio.com/docs/devcontainers/containers) ማስኬድ ይችላሉ። ኮንቴይነርዎ (container) መሥራት ከጀመረ በኋላ Jupyter Notebookን በሚከተለው መንገድ ያስጀምሩ፦

```sh
# Create your own password when prompted
jupyter server password

# Then, launch Jupyter Notebook; enter your password when prompted
jupyter notebook
```

**ለመልመጃዎቹ የሚያስፈልጉትን የPython ላይብረሪዎች በ`pip` የፓኬጅ አስተዳዳሪ መጫን ይቻላል፦**

```sh
pip install xarray netcdf4 dask
```

[**ለዚህ ትምህርት የሚያስፈልገውን መረጃ ከZenodo እዚህ ማውረድ ይችላሉ።**](https://doi.org/10.5281/zenodo.16896169)


የትምህርቱ ውጤቶች
-----------------

ይህ ኮርስ የሚከተሉትን [በኮምፒውቴሽናል የመረጃ ሳይንስ ዋና ዋና ብቃቶች (Core Competencies)](https://github.com/OpenClimateScience/Core-Competencies/blob/main/ScienceCore-Competencies.md) ይሸፍናል፦

- ትርጉም ያላቸው የፋይል ስሞችን ይመርጣል (CC1.3)
- በኮድ፣ በውጤቶችና በሜታዳታ (metadata) መካከል ያለውን ግንኙነት ይመዘግባል (CC1.5)
- ሶፍትዌሮችንና ጥገኛ ሶፍትዌሮችን (dependencies) ለመጫንና ለማስተዳደር የፓኬጅ አስተዳዳሪ ይጠቀማል (CC1.10)
- ባለብዙ ልኬት አሬዮችን (multi-dimensional arrays) ይረዳል (CC2.3)
- የኮምፒውተር የሥራ ሂደትን (workflow) ወደ ትልቅ መጠን ማስፋት ይችላል (CC2.6)
- ግልጽና ገላጭ የሆኑ የተለዋዋጭ ስሞችን ይመርጣል (CC3.8)
- የሶፍትዌር ልቀቶችንና የስሪት አሰጣጥን (versioning) ይረዳል (CC4.4)
- ኮዱ በሚሠራበት ጊዜ ግምቶችን ለማረጋገጥ assertion-ዎችን ይጠቀማል (CC4.7)
- የጎንዮሽ ተጽዕኖ (side effects) የሌላቸው አጫጭርና ቀላል ፋንክሽኖችን (functions) ይጽፋል (CC4.9)

**በተጨማሪም ተማሪዎች የሚከተሉትን እንዴት ማድረግ እንደሚችሉ ይማራሉ፦**

- የPython ፓኬጆችን መጫንና ማስተዳደር
- በርካታ የHDF ፋይሎችን አዋሕዶ ወደ አንድ `xarray.Dataset` ማስገባት
- የESRI Shapefileን በመጠቀም ከ`xarray.Dataset` ውስጥ የተወሰነውን ክፍል ለይቶ ማውጣት
- በESRI Shapefile መሠረት የራስተር መረጃን መቁረጥና ወደ ሌላ ፕሮጀክሽን (projection) መቀየር
- የዝናብ፣ የትነትና የዕፅዋት ትንፋሽ እና የገጽ ፍሳሽ (runoff) መረጃዎችን በመጠቀም የውሃ ሚዛንን ማስላት
- በምርምር ሶፍትዌር ላይ የሚደረጉ ለውጦችን ለመከታተልና ምትኬ (backup) ለመያዝ Gitን እና Githubን መጠቀም


ጥቅም ላይ የዋሉ የአየር ንብረት የመረጃ ስብስቦች
---------------------

- ወርሃዊ ጠቅላላ የዝናብ መጠን ከ[NASA IMERG-Final](https://dx.doi.org/10.5067/GPM/IMERG/3B-MONTH/07)
- ዓመታዊ የትነትና የዕፅዋት ትንፋሽ መረጃ ከ[NASA MODIS MOD16 የመረጃ ውጤት](https://lpdaac.usgs.gov/products/mod16a2v061/)
- [ከNASA GRACE እና GRACE-FO ተልዕኮዎች የተገኘ የየብስ የውሃ ክምችት መዛባት](https://podaac.jpl.nasa.gov/dataset/TELLUS_GRAC-GRFO_MASCON_CRI_GRID_RL06.1_V3)
- የገጽ ፍሳሽ መረጃ ከ[HYSETS የመረጃ ቋት](https://doi.org/10.1038/s41597-020-00583-2)


ምስጋና
----------------

ይህ ሥርዓተ ትምህርት እውን የሆነው ከNASA Transition to Open Science (TOPS) Training ፕሮግራም (80NSSC23K0864) በተገኘ የገንዘብ ድጋፍ ነው፤ ፕሮግራሙ [የNASA TOPS ፕሮግራም](https://nasa.github.io/Transform-to-Open-Science/) አካል ነው።
