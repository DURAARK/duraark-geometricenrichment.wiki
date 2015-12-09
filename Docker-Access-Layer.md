# WP4/WP5 Microservice Infrastructure Manual

## Overview

The general microservice structure of the geometric enrichment components can best be described visually by the following image:

In the diagram, cyan blocks represent file types and purple'ish blocks represent docker components (labels actually represent docker hub image names, so for example “docker pull paulhilbert/e57-processor” should work).

Note that at the moment compression is not finished, but will be included for the final deliverable.

## Example Usage

In order to exemplify the usage of our components we will show a quick walkthrough for a test dataset. We will denote the example pointcloud file as **a.e57** and the example IFC file as **b.ifc**. We also assume a docker installation and a working directory at /home/user/work/.

## File Preprocessing

The geometric enrichment components actually don't work on the original files but rather preprocessed versions. This is in order to avoid estimating normals or converting IFC to triangle meshes multiple times.

For pointclouds the internal format is called **.e57n** (for “E57 + normals”) and for the processed IFC we actually have several files - a single JSON format file with the extension **.ifcmesh** and a corresponding folder with Wavefront .obj files for each object in the IFC file).

Spoken in commands we will do: 

```
docker run --rm -v /home/user/work:/work paulhilbert/e57-processor --input /work/a.e57 --output /work/a.e57n -l 0.02
```

This will process the point cloud e57 file and create a new subsampled \*\*a.e57n\*\* which we will use for further processing.

Similarly we will process the **.ifc** file: 

```
docker run --rm -v /home/user/work:/work paulhilbert/ifc-mesh-extract --input /work/b.ifc --output /work/objs --json /work/b.ifcmesh -s
```

This will create a JSON description file **b.ifcmesh** and a subfolder **objs** with mesh files. For further processing we only use the JSON file (which links the mesh files relatively - just take a glance into the JSON file to see what's going on in there).

At this point we have all the data we need for “enrichment”. For example:

## Reconstruction

In order to create an IFC reconstruction of our point cloud we can use: 

```
docker run --rm -v /home/user/work:/work --input /work/a.e57n --output /work/reconstruction.ifc --outputjson /work/reconstruction.json
```

This will create both, an **.ifc** as well as **.json** version of the reconstruction. The latter is used for the RISE toolset. Note that we could also perform the above mentioned **.ifcmesh** generation for this reconstructed IFC again and use it instead of our **b.ifcmesh** in the following examples.

## Automatic Registration

Since both representations - the pointcloud **.e57n** and the BIM **.ifcmesh** one - are probably not geometrically aligned yet we may perform an additional automatic registration step in order to get a **.rdf** format registration description file:

```
docker run --rm -v /home/user/work:/work ochi/duraark\_autoreg --repra /work/a.e57n --reprb /work/b.ifcmesh --output /work/registration.rdf
```

## Association

In order to associate point cloud subsets with IFC entities, we can use the association service which will provide us with an **.rdf** description of the association information:

```
docker run --rm -v /home/user/work:/work paulhilbert/duraark\_assoc --pointcloud /work/a.e57n --ifc\_mesh /work/b.ifcmesh --registration /work/registration.rdf --output-file /work/association.rdf --epsilon 0.1
```

Note that in case of already aligned datasets (for example when using a reconstructed IFC), the registration flag may optionally be omitted.

## Difference Detection

Despite best efforts to explain this, there is a continuous request for the difference detection component although there is no such thing and has never been such a thing.

But there's no “nothing” which couldn't possibly be replaced by “something”, especially “something software”, so here it finally is: The DURAARK Difference Detection Component! It uses the association output from above in order to color points of a point cloud:

```
docker run --rm -v /home/user/work:/work paulhilbert/duraark\_diffdetect --input /work/a.e57n --assoc /work/association.rdf --output /work/differences.e57n
```

“So how is that useful? I could do that myself in my own visualization environment!” one might ask. Well, using the next component we can build a nice potree WebGL visualization using this colored **.e57n**!

## Potree Converter

This component is a modified version of the official PotreeConverter which lacks the importer for LAS/LAZ files but instead has a load plugin for (optionally colored) **.e57n** files, so we can e.g. use it to visualize differences:

```
docker run --rm -v /home/user/work:/work -v /srv/http/potree:/http paulhilbert/potreeconverter --generate-page some\_name --outdir /http /work/differences.e57n
```

This assumes the potree root to be at ///srv/http/potree// and will generate the accessible URL /host/potree/examples/some_name.html/.

## Compression

**TBD**