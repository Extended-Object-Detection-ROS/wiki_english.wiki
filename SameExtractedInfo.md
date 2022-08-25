# SameExtractedInfo
Check equality of keys from objects extracted info

## 1. XML-description
### 1.1. Common parameters
 - __Name__ (string, must be set) relation uniqe name
 - __Type__ (string, must be SameExtractedInfo) relation type
### 1.2. Особые параметры
 - __field__ (string, must be set) key name to compare

### 1.3. Example
TODO
```xml
<?xml version="1.0" ?>
<RelationLib>    
    
    <RelationShip Type="SameExtractedInfo" Name="same_marker_id" field="Aruco4:marker_id"/>
        
</RelationLib>

```
