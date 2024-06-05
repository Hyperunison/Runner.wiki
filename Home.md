Welcome to the Runner wiki!


```yaml
SELECT:
  - c1.name
  - c2.name
  - gender
  - race
  - year_of_birth
  ##- c3.name
  ##- d1_line1.name
  ##- d1_line2.name
  ##- d1_line3.name

FROM: [UKBB1, ATLAS1]

JOIN:
  - condition: c1
  - drug_exposure: d1_line1   # 1 line threatment
  - drug_exposure: d1_line2   # 2 line threatment 
  #- drug_exposure: d1_line3   # 3 line threatment
```