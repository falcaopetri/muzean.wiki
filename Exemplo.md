# Pumped Up Kicks

## Muzean
```
tom : F
escala : m 
compasso : 8

#FIRSTPART : 	[G5, F5, F5, D#5, D#5, *, C5, A#4]
[D#5, *, D#5, *, D#5, A#4, C5, A#4]
[D#5, *, D#5, D#5, D#5, *, *, G5]

FIRSTPART
[F5, F5, *, G5, F5, *, *, G5]
FIRSTPART
[G5, F5, F5, G5, F5, D#5, *, *]
```


## Código intermediário Python
```
#!/usr/bin/env python
# -*- coding: utf-8 -*- 

from midiutil.MidiFile import MIDIFile

midi = MIDIFile(1) # Cria um objeto MIDIFile com 1 track

track = 0	# Tracks são enumeradas a partir do 0
time = 0	# Tempo é medido em batidas
channel = 0
duration_scale = 0.5
volume = 100

# Número MIDI das notas utilizadas
G5 = 79
F5 = 77
d5 = 75 # D#5
C5 = 72
a4 = 70 # A#4

def write_notes(notes, durations):
	global time
	for i in range(len(notes)):
		dur = durations[i] * duration_scale
		midi.addNote(track, channel, notes[i], time, dur, volume)
		time += dur

# #FIRSTPART : 	[G5, F5, F5, D#5, D#5, *, C5, A#4]
# 			[D#5, *, D#5, *, D#5, A#4, C5, A#4]
# 			[D#5, *, D#5, D#5, D#5, *, *, G5]
FIRSTPART_notes = [G5, F5, F5, d5, d5, C5, a4, d5, d5, d5, a4, C5, a4, d5, d5, d5, d5, G5]
FIRSTPART_durations = [ 1,  1,  1,  1,  2,  1,  1,  2,  2,  1,  1,  1,  1,  2,  1,  1,  3,  1]	

compasses = [
	[ FIRSTPART_notes, 		FIRSTPART_durations],
	[ [F5, F5, G5, F5, G5], 	[ 1,  2,  1,  3,  1] ], 	# [F5, F5, *, G5, F5, *, *, G5]
	[ FIRSTPART_notes, 		FIRSTPART_durations],
	[ [G5, F5, F5, G5, F5, d5], [ 1,  1,  1,  1,  1,  3] ] 	# [*, F5, F5, G5, F5, D#5, *, *]
]

for compass in compasses:
	write_notes(compass[0], compass[1])

binfile = open("output.mid", 'wb')
midi.writeFile(binfile)
binfile.close()
```