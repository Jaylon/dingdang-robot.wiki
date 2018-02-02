Welcome to the dingdang-robot wiki!

Issue 1: Speed / High pitch sound issue with JABRA Speaker
Status: fixed
Ref URL: https://github.com/alexylem/jarvis/issues/65 help to resolve it.
New .asoundrc:
 pcm.jabra {
        type hw
        card 1
        device 0
        rate 48000
}
pcm.!default {
        type asym
                playback.pcm {
                        type plug
                        slave.pcm "jabra"
        }
                capture.pcm {
                        type plug
                        slave.pcm "hw:1,0"
        }
}

ctl.!default {
        type hw
        card 1
}
