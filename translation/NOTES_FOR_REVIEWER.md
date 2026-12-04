# Notes for the reviewer

## Decisions already applied across all five modules
These were harmonised after translation, so every module uses the same wording. Please change them everywhere if you prefer another term.
- "Best Practice" → **ምርጥ ተሞክሮ**; "Pay Attention" → **ልብ ይበሉ**; "Challenge" (exercise heading) → **ተግዳሮት**
- argument → **አርጉመንት**; bounding box → **የወሰን ሳጥን**; global variable → **ግሎባል ተለዋዋጭ**
- Gregorian months are transliterated (ጃንዋሪ, ኦገስት, …), not Ethiopian months, so dates are not shifted.
- Seasons: ክረምት/በጋ are avoided for northern-hemisphere summer/winter (they mean the Ethiopian rainy/dry seasons); the English is given in brackets instead, e.g. ዊንተር (winter), የበጋ (spring/summer).
- Plot labels, variable names and outputs inside code stay in English, so code runs unchanged and figures render without Ethiopic fonts.
- Problems found in the English source are listed below; they were translated as written, not silently fixed.

## Translator notes, per notebook


## 04_Creating_a_Basin-Scale_Water_Budget

Terms not in the glossary:
- tile (MODIS) = ንጣፍ (tile); data product = የመረጃ ውጤት (product), to avoid ምርት (crop yield); granule = ግራኑል (granule)
- coordinate reference system = የመጋጠሚያ ማጣቀሻ ሥርዓት (CRS); map projection = ፕሮጀክሽን (projection), kept distinct from glossary "projection" (future climate)
- clip = መቁረጥ (clip); bounding box = የወሰን ሳጥን (bounding box); argument (function) = አርጊዩመንት (argument); method = ሜተድ (method)
- scale / offset = የማባዣ (scale) / የማካካሻ (offset) እሴቶች; gap-filled = «gap-filled» (ክፍተቶቹ የተሞሉ)
- discharge = የፍሰት መጠን (discharge rate); drainage area = የፍሳሽ ክልል ስፋት; gauge = የፍሰት መለኪያ ጣቢያ (gauge); water flux = የውሃ ፍሰት (flux); volume = መጠነ ይዘት
- "Best Practice" box = ተመራጭ አሠራር (matched to notebooks 01-02); Yellowstone River = የሎውስቶን ወንዝ, so "of the Yellowstone" is written የየሎውስቶን (please check you are happy with the doubled የ)
- Code comments: the validator treats a comment with no Latin letters as code, so a few comments carry a short English gloss in parentheses, e.g. (filename), (mean), (km2).

Unsure: c35 "*closed basins*" rendered literally as ዝግ ተፋሰሶች; the author means basins whose outlet is gauged, not endorheic basins. c33.L13-14: "water column ... spatially distributing" wording.

Source issues: c2 "Shapfiles" (typo); c9 "part of our study area is located" (missing "that"); c32 "Sydney, Montana" should be Sidney, Montana (written Sidney, as in notebook 02); c51/c58 call ΔS "groundwater storage", though P - (E + R) is total storage change (soil moisture too); kept as written.

## 05_Documenting_our_Water_Budget_Workflow

Terms not in the glossary: remote (repository) = የርቀት (remote); local = አካባቢያዊ (local); branch = ቅርንጫፍ (branch); push = መግፋት; changeset = የለውጥ ስብስብ; initialize = ማስጀመር (initialize); tracked = ክትትል የሚደረግበት (tracked); backup = ምትኬ (backup); peer review = አቻ ግምገማ (peer review); credit = እውቅና (credit); license = ፈቃድ (license); global variable = ግሎባል ተለዋዋጭ (global variable); docstring kept in Latin; "Pay Attention" box = ትኩረት ይስጡ; "All Operating Systems" = ለሁሉም ኦፐሬቲንግ ሲስተሞች (both matched to 01-02).
- Fenced code and terminal output (git status / git diff) are left in English on purpose, including the comment inside the fenced Python example.
- "Github" in prose is written GitHub (the correct name); link texts such as "Github Codespaces" are left as in the source.

Unsure: c1 "manuscript" = የጥናት ጽሑፍ; c3 "source-control management (SCM)" = የምንጭ ኮድ አስተዳደር ሥርዓት.

Source issues: c3/c7 `<span style="color:red">Pay Attention</red>` has a mismatched closing tag (kept as is); c12 "We used included a docstring" (typo); c2 "Section 3" means lesson M3.3.

## README.md (M3)

Translated in place; DOI badge, code blocks and other URLs unchanged; notebook links point to the -AM repo and the curriculum link to /am/curriculum. Notebook titles in the contents list match the c0 headings of all five Amharic notebooks. Source typos: "ERSI Shapefile" (rendered ESRI), "verify assumptions as runtime" (rendered as "at runtime").

## 01_Creating_a_Research_Software_Environment

Terms not in the glossary: version = ስሪት; versioning = የስሪት አሰጣጥ (calendar / semantic = የቀን መቁጠሪያ / ትርጉማዊ); virtual environment = ምናባዊ አካባቢ (virtual environment); installation = ጭነት (installation); activate = ማንቃት; downgrade = ዝቅ ማድረግ (downgrade); feature = ተግባር (feature); bug = ስህተት (bug); backwards-compatible = ከቀደሙት ስሪቶች ጋር የሚጣጣም; literate programming = ገላጭ ፕሮግራሚንግ; interpreter = ኢንተርፕሪተር; home folder = መነሻ ፎልደር; file system = የፋይል ሥርዓት; operating system = ኦፐሬቲንግ ሲስተም; "Pay Attention" = ትኩረት ይስጡ; "Best Practice" = ተመራጭ አሠራር; "(link)" in link text = (ሊንክ).

Unsure: c2 np.infty explanation "ወሰን የለሽ ቁጥር (infinity)"; c3 MAJOR/MINOR/PATCH glossed as «ዋና» / «ንዑስ» / «ጥገና».

Source issues: c5 `<span style="color:red">Pay Attention</red>` mismatched closing tag (kept); c8 "intepereter", "make sure you're virtual environment", "(the for our virtual environment)" — rendered as intended (the kernel of our virtual environment).

## 02_Analyzing_a_Global_Precipitation_Data_Cube

Terms not in the glossary: stocks / flows = ክምችቶች (stocks) / ፍሰቶች (flows); precipitation rate = የዝናብ ምጣኔ (precipitation rate); granule = ግራኑል (granule); coordinates = መጋጠሚያዎች; longitude / latitude = ኬንትሮስ / ኬክሮስ; coordinate reference system = የመጋጠሚያ ማጣቀሻ ሥርዓት (CRS); spatial subsetting / clip = በቦታ ወሰን መቁረጥ / መቁረጥ; bounding box = አራት ማዕዘን ወሰን (bounding box) (notebook 04 uses የወሰን ሳጥን; please pick one); colorbar = የቀለም መለኪያ አሞሌ; gauging station = የውሃ ፍሰት መለኪያ ጣቢያ; axis = ዘንግ; property (of an object) = ንብረት (property); method = ሜተድ; Yellowstone River = የሎውስቶን ወንዝ; Sidney, Montana written ሲድኒ, ሞንታና with "ግዛት/ከተማ" added for readability.
- Code comments are fully Amharic. English in brackets appears only where a term is used for the first time in the notebook, e.g. (CRS).

Unsure: c39 "grossly exaggerating" = እጅግ አጋኖ ያሳያል; c13 "difficult to work with when we are interested in the spatial coordinates".

Source issues: c5 "Shapfiles" (typo); c24 "It's name", "using it's EPSG code" (typos); c19/c24/c26/c39 mismatched `</red>` tags (kept); c31.L18 comment "Only write the file if it doesn't exist" does not match the code below it (it only appends to a list) — translated as written.

## 03_Tracking_Changes_to_Research_Code

Terms not in the glossary: source control management = የምንጭ ኮድ ቁጥጥር አስተዳደር (SCM) (notebook 05 uses የምንጭ ኮድ አስተዳደር ሥርዓት; please pick one); argument = አርጉመንት (notebook 04 has አርጊዩመንት); return value = የሚመለስ እሴት; optional argument = አማራጭ አርጉመንት; boilerplate code = ተደጋጋሚ መደበኛ ኮድ; global variable = ሁሉን አቀፍ ተለዋዋጭ (notebook 05 has ግሎባል ተለዋዋጭ); branch = ቅርንጫፍ; plain-text / binary file = ተራ ጽሑፍ / ባይነሪ ፋይል; back-up = ምትኬ; statement = መግለጫ; "Challenge" = ተግዳሮት.
- Left in English on purpose: the commented-out code in c2 (L17-L20), the HTML `<code>` excerpt in c5, the fenced script in c8/c9 (including its comments), and all Git terminal output.

Unsure: c1 the italic question rendered «…የመፈለጉ ዕድል ሰፊ ነው?».

Source issues: c7 names the function `hdf_to_xarray_dataset()` but the code defines `hdf5_to_xarray_dataset()` (inline code kept as written); c6 docstring says "daily data" though the data are monthly (code, untouched); c8 script comment "out basin's boundary" (typo, in code); c10 "Github" written GitHub.
