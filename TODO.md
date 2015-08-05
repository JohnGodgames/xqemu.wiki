    -fix windows
    -properly implement dvd authentication
    -maintainable automated testing
    -figure out how to attack timing
    -bootrom shim
    
    -get graphics working!
      -fix modesetting
      -more fixed function support
      -sane and smart surface caching
      -need threaded puller
      -nv2a PIO stuff so xbox-linux boots?
      -fix /all/ the bugs!
    
    -get audio working!
      -fix how ac97 is wired up?
      -make the dsp useful
    
    -chihiro stuff!
      -fix bios error
      -try booting a game
        -need to do naomi gdrom/pic decryption stuff...

    -current random bugs!
      -nv2a context switching race condition

    -fix xpad
    -fatx/xiso virtual block devices
    -connect ACPI,SMC interrupts
    -clean up device initialization
      -everything should go through qdev?
    -load/write eeprom from file

    -get rid of annoying nv2a proxy struct shit