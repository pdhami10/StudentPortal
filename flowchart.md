# Flowchart for area_of_rectangle function

```mermaid
flowchart TD
    Start([Start: area_of_rectangle w, h]) --> CheckInput{w <= 0 or h <= 0?}
    CheckInput -->|Yes| ReturnNone[Return None]
    CheckInput -->|No| Calculate[Calculate area = w * h]
    Calculate --> ReturnArea[Return w * h]
    ReturnNone --> End([End])
    ReturnArea --> End([End])
```

## Function Logic

**Function:** `area_of_rectangle(w, h)`

**Control Flow:**
1. Function starts with parameters `w` (width) and `h` (height)
2. Checks if either `w <= 0` or `h <= 0`
   - If TRUE: Returns `None` (invalid dimensions)
   - If FALSE: Proceeds to calculate area
3. Calculates area as `w * h`
4. Returns the calculated area
5. Function ends
