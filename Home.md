# duraark-geometricenrichment

The **duraark-geometricenrichment** service provides a toolset to work with point clouds (E57) and BIM models (IFC).

Its main components are (with the implementation status in parentheses):

* File preprocessing: paulhilbert/e57-processor  
(REST :x: / Docker :white_check_mark:)
* BIM reconstruction: ochi/duraark_pc2bim  
(REST :white_check_mark: / Docker :white_check_mark:)
* (Automatic) registration of point clouds and BIM models: ochi/duraark_autoreg  
(REST :x: / Docker :white_check_mark:)
* Association of point clouds and BIM models: paulhilbert/duraark_assoc  
(REST :x: / Docker :white_check_mark:)
* Difference detection between point clouds and BIM models: paulhilbert/duraark_diffdetect  
(REST :x: / Docker :white_check_mark:)
* Point cloud to potree converter: paulhilbert/potreeconverter  
(REST :x: / Docker :white_check_mark:)
* Point cloud compression: paulhilbert/compress_e57n  
(REST :x: / Docker :x:)
We provide different access layers for this functionality:

[REST Access Layer (under development)](https://github.com/DURAARK/duraark-geometricenrichment/wiki/REST-Access-Layer)

[Docker Access Layer (feature complete)](https://github.com/DURAARK/duraark-geometricenrichment/wiki/Docker-Access-Layer)