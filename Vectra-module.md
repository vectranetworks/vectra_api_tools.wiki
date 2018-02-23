To get started with the Vectra module, you will first want to instatiate an instance of the VectraClient
```python
import vat.vectra as vectra

# client for v1 api
vc = vectra.VectraClient(url='https://www.example.com', user='foo', password='bar', verify=False)

# client for v2 api
vc = vectra.VectraClient(url='https://www.example.com', token='auipvauineiqubvadsnqveru', verify=False)
```
