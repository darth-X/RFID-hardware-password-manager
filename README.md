# Required Hardware
You would need the following:
* Arduino Micro
* OLED display (define resolution in code)
* RFID reader and card
* Two buttons for navigation
* breadboard and wires for connection

# Workings?
Begin by defining passwords inside the 'pass' variable in the format '{"label", "password"}'. After selecting the correct label, scan the RDID card on the reader for it to kype the password + ENTER for you. <br>
A checkmark displays after it has successfully verified the RFID card and typed the password. <br><br>

Make sure to update 'key' defination to fit whatever your RFID key is. This can be done by manually reading the key's value via example codes inside Arduino IDE.
