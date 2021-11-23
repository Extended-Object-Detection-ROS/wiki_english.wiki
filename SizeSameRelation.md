# SizeSame
Checks that the areas of two features are identical, with some error.
S(o1) *(1 + error) > S(o2) && S(o1) * (1 - error) < S(o2)

## 1. XML-description
### 1.1. Common params
 - __Name__ (string, must be set) Inuque name of relation
 - __Type__ (string, must be SameSize) Relation type
### 1.2. Extra parameters
 - __error__ (double, default: 0.1) Allowed size difference 

### 1.3. Example
TODO
```xml
<?xml version="1.0" ?>
<RelationLib>    
    
    <RelationShip Type="SizeSame" Name="same_size" error="0.1"/>
        
</RelationLib>

```
