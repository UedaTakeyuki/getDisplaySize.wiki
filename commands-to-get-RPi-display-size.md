# Physical display size

## tvservice -s

```
pi@raspberrypi:~ $ tvservice -s
state 0xa [HDMI CEA (16) RGB lim 16:9], 1920x1080 @ 60.00Hz, progressive
```

# Losical display size (frame buffer size)

## fbset -s

```
pi@raspberrypi:~ $ fbset -s

mode "1872x1048"
    geometry 1872 1048 1872 1048 32
    timings 0 0 0 0 0 0 0
    rgba 8/16,8/8,8/0,8/24
endmode
```

## /sys/class/graphics/fb0/virtual_size

```
pi@raspberrypi:~ $ cat /sys/class/graphics/fb0/virtual_size
1872,1048
```