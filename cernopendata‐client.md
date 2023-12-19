# cernopendata-client

cernopendata-client is a command-line tool to facilitate downloading files from the [CERN Open Data portal](http://opendata.cern.ch/). The tool enables to query datasets hosted on the CERN Open Data portal and to download and verify the individual data set files.

See full documentation [here](https://cernopendata-client.readthedocs.io/en/latest/index.html)

## Installation and Setup
```
pip install --user cernopendata-client
```

## Usage 
General usage is `cernopendata-client <COMMAND> --recid <RECORD_ID> <CUSTOMIZATIONS>` . The `recid` can be replaced by the doi of the dataset as well.

Here we describe the features of the clint using a simulated sample from CMS-Opendata collection.

Sample : [/DYJetsToLL_M-50_HT-200to400_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIIFall15MiniAODv2-PU25nsData2015v1_76X_mcRun2_asymptotic_v12-v1/MINIAODSIM](https://opendata.cern.ch/record/16446)

Record ID : 16446

DOI : [10.7483/OPENDATA.CMS.YJ6G.Z35T](http://doi.org/10.7483/OPENDATA.CMS.YJ6G.Z35T)

* To get the full meta-data for a specific record 
```
cernopendata-client <command> --recid 16446
```
* To get the custom items from the meta-data for a specific record.  ( other things one may try out `distribution.number_files` ,`distribution.number_events`,`abstract.description`)
```
cernopendata-client get-metadata --recid 16446 --output-value title
```
Here is an example of  commands that might come in handy
```bash
[user1@ui3 ~]$ cernopendata-client get-metadata --recid 16446 --output-value title
/DYJetsToLL_M-50_HT-200to400_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIIFall15MiniAODv2-PU25nsData2015v1_76X_mcRun2_asymptotic_v12-v1/MINIAODSIM

[user1@ui3 ~]$ cernopendata-client get-metadata --recid 16446 --output-value distribution.number_files
23

[user1@ui3 ~]$ cernopendata-client get-metadata --recid 16446 --output-value distribution.number_events
962195
```
* Generate a list of files in a record. ( the file list made from this step can be used to setup the condor jobs )
```
cernopendata-client get-file-locations --recid 16446
# if you plan to acces the files using xrootd

cernopendata-client get-file-locations --recid 16446 --protocol xrootd
```
* Download files from a record
  - Download all the files. The command will download files into a local directory <RECID> after the record ID input parameter.
    ```
    cernopendata-client download-files --recid 16446
    ```
  - Download a single / multiple / range of files
    ```
    cernopendata-client download-files --recid 16446 --filter-range 1-2,5-7
    cernopendata-client download-files --recid 5500  --filter-regexp py
    cernopendata-client download-files --recid 16446 --filter-name FC4038CD-40B8-E511-AAD4-D8D385FF344F.root,02EA1AC3-40B8-E511-8AE8-3417EBE7009F.root
    ```

   
