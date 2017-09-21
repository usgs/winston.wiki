# Global

## Replace individual scripts with single execution interface

```sh
% java -jar winston.jar WWS wws.config
% java -jar winston.jar ImportEW
```

### Implement internal console?
```sh
% java -jar winston.jar console
```

### Implement super daemon?
```sh
% java -jar winston.jar start
% java -jar winston.jar stop
% java -jar winston.jar reconfigure
```

# ImportEW
### Filter waveforms before calculating heli table 

[Issue #20](https://github.com/usgs/winston/issues/20)

Intent is to allow broadband and short period helicorders to appear similar.