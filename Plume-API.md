Documentation at: https://plume.readme.io/v1.0/docs

# Sample of call to pollution/forecast

```
{"latitude":48.85,"longitude":2.294,"hourly":
  [
  {"timestamp":1499047200,"avg":
    {"PM":{"pi":26,"aqi":54.51,"aqi_cn":21.54},"NO2":{"value_upm":45.4987,"pi":24,"aqi":22.83,"aqi_cn":22.75},"PM10":{"value_upm":21.5432,"pi":22,"aqi":19.95,"aqi_cn":21.54},"PM2_5":{"value_upm":13.0821,"pi":26,"aqi":54.51,"aqi_cn":18.69},"O3":{"value_upm":29.9554,"pi":12,"aqi":12.08,"aqi_cn":9.36},"overall":{"pi":26,"aqi":54.51,"aqi_cn":22.75}}},
  {"timestamp":1499050800,"avg":
    {"PM":{"pi":35,"aqi":62.23,"aqi_cn":28.37},"NO2":{"value_upm":64.2467,"pi":38,"aqi":32.24,"aqi_cn":32.12},"PM10":{"value_upm":28.3707,"pi":28,"aqi":26.27,"aqi_cn":28.37},"PM2_5":{"value_upm":17.3647,"pi":35,"aqi":62.23,"aqi_cn":24.81},"O3":{"value_upm":28.6193,"pi":11,"aqi":11.54,"aqi_cn":8.94},"overall":{"pi":38,"aqi":62.23,"aqi_cn":32.12}}},
  {"timestamp":1499054400,"avg":
    {"PM":{"pi":36,"aqi":63.97,"aqi_cn":31.33},"NO2":{"value_upm":69.4731,"pi":42,"aqi":34.86,"aqi_cn":34.74},"PM10":{"value_upm":31.3349,"pi":31,"aqi":29.01,"aqi_cn":31.33},"PM2_5":{"value_upm":18.1955,"pi":36,"aqi":63.97,"aqi_cn":25.99},"O3":{"value_upm":26.8993,"pi":11,"aqi":10.85,"aqi_cn":8.41},"overall":{"pi":42,"aqi":63.97,"aqi_cn":34.74}}},
  {"timestamp":1499058000,"avg":
    {"PM":{"pi":35,"aqi":62.82,"aqi_cn":31.17},"NO2":{"value_upm":69.5544,"pi":42,"aqi":34.9,"aqi_cn":34.78},"PM10":{"value_upm":31.17,"pi":31,"aqi":28.86,"aqi_cn":31.17},"PM2_5":{"value_upm":17.6434,"pi":35,"aqi":62.82,"aqi_cn":25.2},"O3":{"value_upm":25.809,"pi":10,"aqi":10.41,"aqi_cn":8.07},"overall":{"pi":42,"aqi":62.82,"aqi_cn":34.78}}},
  {"timestamp":1499061600,"avg":
    {"PM":{"pi":33,"aqi":60.23,"aqi_cn":31.97},"NO2":{"value_upm":59.8686,"pi":35,"aqi":30.04,"aqi_cn":29.93},"PM10":{"value_upm":31.9672,"pi":32,"aqi":29.6,"aqi_cn":31.97},"PM2_5":{"value_upm":16.4071,"pi":33,"aqi":60.23,"aqi_cn":23.44},"O3":{"value_upm":24.8005,"pi":10,"aqi":10,"aqi_cn":7.75},"overall":{"pi":35,"aqi":60.23,"aqi_cn":31.97}}},
  {"timestamp":1499065200,"avg":
    {"PM":{"pi":35,"aqi":64.14,"aqi_cn":34.61},"NO2":{"value_upm":54.3203,"pi":31,"aqi":27.26,"aqi_cn":27.16},"PM10":{"value_upm":34.6119,"pi":35,"aqi":32.05,"aqi_cn":34.61},"PM2_5":{"value_upm":15.3936,"pi":31,"aqi":64.14,"aqi_cn":21.99},"O3":{"value_upm":34.2401,"pi":14,"aqi":13.81,"aqi_cn":10.7},"overall":{"pi":35,"aqi":64.14,"aqi_cn":34.61}}},
  {"timestamp":1499068800,"avg":
    {"PM":{"pi":33,"aqi":58.56,"aqi_cn":32.52},"NO2":{"value_upm":49.7736,"pi":27,"aqi":24.98,"aqi_cn":24.89},"PM10":{"value_upm":32.5157,"pi":33,"aqi":30.11,"aqi_cn":32.52},"PM2_5":{"value_upm":14.0539,"pi":28,"aqi":58.56,"aqi_cn":20.08},"O3":{"value_upm":41.3658,"pi":17,"aqi":16.68,"aqi_cn":12.93},"overall":{"pi":33,"aqi":58.56,"aqi_cn":32.52}}},
  {"timestamp":1499072400,"avg":
    {"PM":{"pi":28,"aqi":48.6,"aqi_cn":27.54},"NO2":{"value_upm":43.2309,"pi":22,"aqi":21.69,"aqi_cn":21.62},"PM10":{"value_upm":27.5384,"pi":28,"aqi":25.5,"aqi_cn":27.54},"PM2_5":{"value_upm":11.6644,"pi":23,"aqi":48.6,"aqi_cn":16.66},"O3":{"value_upm":47.9386,"pi":19,"aqi":19.33,"aqi_cn":14.98},"overall":{"pi":28,"aqi":48.6,"aqi_cn":27.54}}},
  {"timestamp":1499076000,"avg":
    {"PM":{"pi":27,"aqi":47.47,"aqi_cn":27.06},"NO2":{"value_upm":42.3188,"pi":22,"aqi":21.24,"aqi_cn":21.16},"PM10":{"value_upm":27.0558,"pi":27,"aqi":25.05,"aqi_cn":27.06},"PM2_5":{"value_upm":11.3929,"pi":23,"aqi":47.47,"aqi_cn":16.28},"O3":{"value_upm":55.2231,"pi":23,"aqi":22.27,"aqi_cn":17.26},"overall":{"pi":27,"aqi":47.47,"aqi_cn":27.06}}},
  {"timestamp":1499079600,"avg":
    {"PM":{"pi":30,"aqi":52.26,"aqi_cn":29.82},"NO2":{"value_upm":47.9496,"pi":26,"aqi":24.06,"aqi_cn":23.97},"PM10":{"value_upm":29.8212,"pi":30,"aqi":27.61,"aqi_cn":29.82},"PM2_5":{"value_upm":12.5422,"pi":25,"aqi":52.26,"aqi_cn":17.92},"O3":{"value_upm":59.0777,"pi":25,"aqi":23.82,"aqi_cn":18.46},"overall":{"pi":30,"aqi":52.26,"aqi_cn":29.82}}},
  {"timestamp":1499083200,"avg":
    {"PM":{"pi":29,"aqi":61.25,"aqi_cn":25.43},"NO2":{"value_upm":40.1009,"pi":20,"aqi":20.12,"aqi_cn":20.05},"PM10":{"value_upm":25.4297,"pi":25,"aqi":23.55,"aqi_cn":25.43},"PM2_5":{"value_upm":14.6994,"pi":29,"aqi":61.25,"aqi_cn":21},"O3":{"value_upm":61.1714,"pi":27,"aqi":24.67,"aqi_cn":19.12},"overall":{"pi":29,"aqi":61.25,"aqi_cn":25.43}}},
  {"timestamp":1499086800,"avg":
    {"PM":{"pi":26,"aqi":45.06,"aqi_cn":26.43},"NO2":{"value_upm":44.6734,"pi":24,"aqi":22.42,"aqi_cn":22.34},"PM10":{"value_upm":26.4341,"pi":26,"aqi":24.48,"aqi_cn":26.43},"PM2_5":{"value_upm":10.8153,"pi":22,"aqi":45.06,"aqi_cn":15.45},"O3":{"value_upm":62.1901,"pi":27,"aqi":25.08,"aqi_cn":19.43},"overall":{"pi":27,"aqi":45.06,"aqi_cn":26.43}}},
  {"timestamp":1499090400,"avg":
    {"PM":{"pi":25,"aqi":42.38,"aqi_cn":24.63},"NO2":{"value_upm":44.1982,"pi":23,"aqi":22.18,"aqi_cn":22.1},"PM10":{"value_upm":24.6307,"pi":25,"aqi":22.81,"aqi_cn":24.63},"PM2_5":{"value_upm":10.17,"pi":20,"aqi":42.38,"aqi_cn":14.53},"O3":{"value_upm":62.0519,"pi":27,"aqi":25.02,"aqi_cn":19.39},"overall":{"pi":27,"aqi":42.38,"aqi_cn":24.63}}},
  {"timestamp":1499094000,"avg":
    {"PM":{"pi":22,"aqi":42.75,"aqi_cn":22.29},"NO2":{"value_upm":42.2539,"pi":22,"aqi":21.2,"aqi_cn":21.13},"PM10":{"value_upm":22.2929,"pi":22,"aqi":20.64,"aqi_cn":22.29},"PM2_5":{"value_upm":10.2598,"pi":21,"aqi":42.75,"aqi_cn":14.66},"O3":{"value_upm":57.7979,"pi":25,"aqi":23.31,"aqi_cn":18.06},"overall":{"pi":25,"aqi":42.75,"aqi_cn":22.29}}},
  {"timestamp":1499097600,"avg":
    {"PM":{"pi":22,"aqi":44.95,"aqi_cn":21.92},"NO2":{"value_upm":47.0186,"pi":25,"aqi":23.59,"aqi_cn":23.51},"PM10":{"value_upm":21.9161,"pi":22,"aqi":20.29,"aqi_cn":21.92},"PM2_5":{"value_upm":10.7884,"pi":22,"aqi":44.95,"aqi_cn":15.41},"O3":{"value_upm":55.177,"pi":23,"aqi":22.25,"aqi_cn":17.24},"overall":{"pi":25,"aqi":44.95,"aqi_cn":23.51}}},
  {"timestamp":1499101200,"avg":
    {"PM":{"pi":21,"aqi":36.1,"aqi_cn":21},"NO2":{"value_upm":44.9912,"pi":24,"aqi":22.58,"aqi_cn":22.5},"PM10":{"value_upm":20.9961,"pi":21,"aqi":19.44,"aqi_cn":21},"PM2_5":{"value_upm":8.66493,"pi":17,"aqi":36.1,"aqi_cn":12.38},"O3":{"value_upm":55.1565,"pi":23,"aqi":22.24,"aqi_cn":17.24},"overall":{"pi":24,"aqi":36.1,"aqi_cn":22.5}}},
  {"timestamp":1499104800,"avg":
    {"PM":{"pi":20,"aqi":36.88,"aqi_cn":20.49},"NO2":{"value_upm":45.0317,"pi":24,"aqi":22.6,"aqi_cn":22.52},"PM10":{"value_upm":20.4861,"pi":20,"aqi":18.97,"aqi_cn":20.49},"PM2_5":{"value_upm":8.85033,"pi":18,"aqi":36.88,"aqi_cn":12.64},"O3":{"value_upm":52.9758,"pi":22,"aqi":21.36,"aqi_cn":16.55},"overall":{"pi":24,"aqi":36.88,"aqi_cn":22.52}}},
  {"timestamp":1499108400,"avg":
    {"PM":{"pi":24,"aqi":49.29,"aqi_cn":19.35},"NO2":{"value_upm":45.1887,"pi":24,"aqi":22.68,"aqi_cn":22.59},"PM10":{"value_upm":19.3488,"pi":19,"aqi":17.92,"aqi_cn":19.35},"PM2_5":{"value_upm":11.8286,"pi":24,"aqi":49.29,"aqi_cn":16.9},"O3":{"value_upm":46.3569,"pi":19,"aqi":18.69,"aqi_cn":14.49},"overall":{"pi":24,"aqi":49.29,"aqi_cn":22.59}}},
  {"timestamp":1499112000,"avg":
    {"PM":{"pi":22,"aqi":44.83,"aqi_cn":19.54},"NO2":{"value_upm":43.067,"pi":22,"aqi":21.61,"aqi_cn":21.53},"PM10":{"value_upm":19.5433,"pi":20,"aqi":18.1,"aqi_cn":19.54},"PM2_5":{"value_upm":10.7593,"pi":22,"aqi":44.83,"aqi_cn":15.37},"O3":{"value_upm":42.6251,"pi":17,"aqi":17.19,"aqi_cn":13.32},"overall":{"pi":22,"aqi":44.83,"aqi_cn":21.53}}},
  {"timestamp":1499115600,"avg":
    {"PM":{"pi":21,"aqi":37.9,"aqi_cn":20.92},"NO2":{"value_upm":39.3936,"pi":20,"aqi":19.77,"aqi_cn":19.7},"PM10":{"value_upm":20.9181,"pi":21,"aqi":19.37,"aqi_cn":20.92},"PM2_5":{"value_upm":9.09604,"pi":18,"aqi":37.9,"aqi_cn":12.99},"O3":{"value_upm":41.9647,"pi":17,"aqi":16.92,"aqi_cn":13.11},"overall":{"pi":21,"aqi":37.9,"aqi_cn":20.92}}},
  {"timestamp":1499119200,"avg":
    {"PM":{"pi":20,"aqi":40.5,"aqi_cn":19.76},"NO2":{"value_upm":35.2842,"pi":18,"aqi":17.71,"aqi_cn":17.64},"PM10":{"value_upm":19.7565,"pi":20,"aqi":18.29,"aqi_cn":19.76},"PM2_5":{"value_upm":9.71969,"pi":19,"aqi":40.5,"aqi_cn":13.89},"O3":{"value_upm":38.3199,"pi":15,"aqi":15.45,"aqi_cn":11.97},"overall":{"pi":20,"aqi":40.5,"aqi_cn":19.76}}},
  {"timestamp":1499122800,"avg":
    {"PM":{"pi":20,"aqi":37.2,"aqi_cn":19.66},"NO2":{"value_upm":31.2349,"pi":16,"aqi":15.67,"aqi_cn":15.62},"PM10":{"value_upm":19.6596,"pi":20,"aqi":18.2,"aqi_cn":19.66},"PM2_5":{"value_upm":8.92805,"pi":18,"aqi":37.2,"aqi_cn":12.75},"O3":{"value_upm":37.1989,"pi":15,"aqi":15,"aqi_cn":11.62},"overall":{"pi":20,"aqi":37.2,"aqi_cn":19.66}}},
  {"timestamp":1499126400,"avg":
    {"PM":{"pi":20,"aqi":37.06,"aqi_cn":19.61},"NO2":{"value_upm":26.4943,"pi":13,"aqi":13.3,"aqi_cn":13.25},"PM10":{"value_upm":19.6053,"pi":20,"aqi":18.15,"aqi_cn":19.61},"PM2_5":{"value_upm":8.89358,"pi":18,"aqi":37.06,"aqi_cn":12.71},"O3":{"value_upm":36.6818,"pi":15,"aqi":14.79,"aqi_cn":11.46},"overall":{"pi":20,"aqi":37.06,"aqi_cn":19.61}}},
  {"timestamp":1499130000,"avg":
    {"PM":{"pi":23,"aqi":48.75,"aqi_cn":20.3},"NO2":{"value_upm":33.282,"pi":17,"aqi":16.7,"aqi_cn":16.64},"PM10":{"value_upm":20.2977,"pi":20,"aqi":18.79,"aqi_cn":20.3},"PM2_5":{"value_upm":11.7008,"pi":23,"aqi":48.75,"aqi_cn":16.72},"O3":{"value_upm":35.0796,"pi":14,"aqi":14.15,"aqi_cn":10.96},"overall":{"pi":23,"aqi":48.75,"aqi_cn":20.3}}},
  {"timestamp":1499133600,"avg":
    {"PM":{"pi":24,"aqi":49.18,"aqi_cn":23.32},"NO2":{"value_upm":47.1095,"pi":25,"aqi":23.64,"aqi_cn":23.55},"PM10":{"value_upm":23.3198,"pi":23,"aqi":21.59,"aqi_cn":23.32},"PM2_5":{"value_upm":11.804,"pi":24,"aqi":49.18,"aqi_cn":16.86},"O3":{"value_upm":32.3818,"pi":13,"aqi":13.06,"aqi_cn":10.12},"overall":{"pi":25,"aqi":49.18,"aqi_cn":23.55}}}]}
```

The API returns an hourly report for the past 24 hours.
+ Each hour has a timestamp and an average of the values:
``` 
{"PM":{"pi":22,"aqi":44.95,"aqi_cn":21.92},
"NO2":{"value_upm":47.0186,"pi":25,"aqi":23.59,"aqi_cn":23.51},
"PM10":{"value_upm":21.9161,"pi":22,"aqi":20.29,"aqi_cn":21.92},
"PM2_5":{"value_upm":10.7884,"pi":22,"aqi":44.95,"aqi_cn":15.41},
"O3":{"value_upm":55.177,"pi":23,"aqi":22.25,"aqi_cn":17.24},
"overall":{"pi":25,"aqi":44.95,"aqi_cn":23.51}}},
```