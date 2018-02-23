Vectra API Tools (aka VAT) is a library, currently consisting of three modules, that can be imported into your python interpreter. To avoid conflict or risk of impacting your existing python environment, it is recommended to install in a [virtual environment](https://virtualenv.pypa.io/en/stable/).  
* _cli.py_ is a set of common parameters which can be imported into scripts which are designed to be run from the command line
* _stix_taxii.py_ is a module that provides a taxii client to ingest threat feeds and write to STIX file
* _vectra.py_ is module that provides methods that simplify interaction with the Vectra API. There are methods to support most entities including hosts, detections, and threat feeds.

**Installation**  
To install run the following command from the root directory:
```
python setup.py install
```
Once installed, VAT can be imported into any python code using the following:
```python
import vat
```
or scripts can be run by changing the the script directory and running
```
python <script>
```
Help is available for all scripts using the -h or --help flag

