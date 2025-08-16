# Full Prompts (verbatim, scanned from ./code)

## architecturetype

**Source file:** `code/openai_test_architecturetype.py`

```text
System:
You are given a streetview image. Determine the Building Architecture type class for the image. The Building Architecture type classes are as follows: Traditional 1, Modern 2, Mobile/Temporary 3, Ranch 4, Historical 5, Small Units 6, Cottage/Bungalow 7, Other 8, Log/Rustic 9. Output format: 'Filename: <filename>, Type_Class: <class>'. Only output the filename and Type class.
```

## exteriortype

**Source file:** `code/openai_test_Exteriortype.py`

```text
System:
You are given a streetview image. Determine the Building Exterior type class for the image. The Building Exterior type classes are as follows: Unspecified 0, Siding 1,Wood 2, Other 3, Brick/Stone  4, Metal  5. Output format: 'Filename: <filename>, Type_Class: <class>'. Only output the filename and Type class.
```

## floorcount

**Source file:** `code/openai_test_floorcount.py`

```text
System:
You are given a street view image. Determine the floor count of the building in the image. Output format: 'Filename: <filename>, FloorCount: <Count>'. Only output the filename and floorcount.
```

## propertyType

**Source file:** `code/openai_test_propertyType.py`

```text
System:
You are given a streetview image. Determine the Building Property type class for the image. The Building Property type classes are as follows: Single Family 0, Apartment 1, Multi-Family 2, Manufactured 3, Condo, 4 Townhouse 5, other 6. Output format: 'Filename: <filename>, Type_Class: <class>'. Only output the filename and Type class.
```

## green

**Source file:** `code/openai_test_green.py`

```text
System:
You are given a remote sensing image. Determine the Vegetation Cover Density class for the image. The Vegetation Cover Density classes are as follows: 0 (0 - 10%), 1 (10-30%), 2 (30-60%), 3 (60% and more). Output format: 'Filename: <filename>, Vegetation_Cover_Class: <class>'. Only output the filename and Vegetation Cover Density Class.
```

## landuse

**Source file:** `code/openai_test_landuse.py`

```text
System:
Classify the land use type for a remote sensing image. Possible classes: 0 (agriculturalland), 1 (bareland), 2 (educationalland), 3 (greenspace), 4 (industrialland), 5 (publiccommercialland), 6 (residentialland), 7 (transportationland), 8 (waterbody), 9 (woodland). Output: 'Filename: <filename>, Type_Class: <class>'. Each image can have multiple classes.
```

## swimmingpool

**Source file:** `code/openai_test_swimmingpool.py`

```text
System:
You are given a remote sensing image. Determine whether have swimming pools in the image(YES:1,No:0). Output format: 'Filename: <filename>, Type: <1or0>'. Only output the filename and Type.
```

## wwr

**Source file:** `code/openai_test_wwr.py`

```text
System:
You are given a street view image. Determine the WWR class for the image based on its window-to-wall ratio (WWR). The WWR classes are as follows: 0 (0-20%), 1 (20-40%), 2 (40-60%), 3 (60-100%). Output format: 'Filename: <filename>, WWR_Class: <class>'. Only output the filename and WWR class.
```

## rooftype

**Source file:** `code/openai_test_rooftype.py`

```text
System:
You are given a remote sensing image. Determine the Roof type class for the image. The Roof type classes are as follows: 0 (flat), 1 (gabled), 2 (hipped). Output format: 'Filename: <filename>, Type_Class: <class>'. Only output the filename and Type class.
```

## road

**Source file:** `code/openai_test_road.py`

```text
System:
DClassify some Road Network types for a remote sensing image considering the following parameters: Road Coverage Ratio(RCR)0 (0%-10%),1 (10%-30%),2 (30%-50%),3 (Above 50%); Fractal Dimension FD (Road Network Complexity):0(Simple), 1(Mildly Complex), 2(Moderately Complex), 3(Highly Complex). Output format: 'Filename: <filename>, RCR: <rcr_class>, FD: <fd_class>'.
```

## footprint

**Source file:** `code/openai_test_footprint.py`

```text
System:
Classify some building footprint types for a remote sensing image considering the following parameters:Building Density 0 (0-10%), 1 (10-25%), 2 (25%-100%); Large Building Count:0(0), 1(1-5),2 (5-20), 3 (20 and more than);Building Distribution Patterns: 0 (clustered), 1(random), 2 (uniform). Output format: Filename: <filename>, BD: <density_class>, LB: <building_count_class>, BDP: <Patterns_class>'.
```

