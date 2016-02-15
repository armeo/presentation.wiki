As root, install program `evtest`

    sudo apt-get install evtest

Run it

    sudo evtest

Find the smart pointer entry, for example

    /dev/input/event6:	Gaon-Int Wireless Presenter

Give the device event number (here 6).
Or interrupt and restart `evtest` giving the device path

    sudo evtest /dev/input/event6

Click on device buttons and read value after `(MSC_SCAN),`

    Event: time 1455575367.579903, type 4 (EV_MSC), code 4 (MSC_SCAN), value 7004b

The interesting value is the scancode `7004b`.

Other interesting values were written at the beginning:

    Input device ID: bus 0x3 vendor 0xef5 product 0x3014 version 0x100

As root, create a file `/etc/udev/hwdb.d/61-smart-pointer.hwdb` and put in it something similar to

    ### Smart pointer UP4-SP-800 binding example ###
    evdev:input:b0003v0EF5p3014*
      KEYBOARD_KEY_7004b=pageup # key marked PAGE UP
      KEYBOARD_KEY_70005=left # key marked PAUSE
      KEYBOARD_KEY_70029=right # key marked START (escape)
      KEYBOARD_KEY_7003e=right # key marked START (F5)
      KEYBOARD_KEY_7004e=pagedown # key marked PAGE DOWN
      KEYBOARD_KEY_70052=b # key marked PREV
      KEYBOARD_KEY_70051=esc # key marked NEXT
      KEYBOARD_KEY_700e2=unknown # key marked ALT-TAB
      KEYBOARD_KEY_7002b=f11 # key marked ALT-TAB

The formula `b0003v0EF5p3014*` is constructed chaining letter `b`, bus value 0x3 using 4 digits (`0003`), letter `v` vendor value 0xef5 using 4 digits (`0EF5`), letter `p`, product value 0x3014 using 4 digits (`3014`), a star `*`. Very important, hex digits **should be capitalized**.

To give the value `pageup` to top key having scancode 0x7004b, write

    KEYBOARD_KEY_7004b=pageup

The word `pageup` on the right of `=` sign comes from https://hal.freedesktop.org/quirk/quirk-keymap-list.txt.

For UP4-SP-800 smart pointer, the keys START and ALT-TAB are special. START generates alternatively scancodes 
`0x70029` and `0x7003e`. ALT-TAB generates 7scancode `0x700e2` followed by scancode `0x7002b`. Here `f11` is used as full screen command on Chrome, Firefox, etc.

To take into account the content of the file, call

    sudo udevadm hwdb --update
    udevadm trigger





 