### Windows
you can get an error during compilation 
`AttributeError: function 'CancelIoEx' not found:`
it need degrade pyserial version
```
pip uninstall pyserial
pip install pyserial==2.7.0
```