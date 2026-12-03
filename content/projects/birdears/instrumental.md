
```sh title="birdears instrumental --help"
Usage: birdears instrumental [options]

  Instrumental melodic dictation (time-based)

Options:
  -m, --mode <mode>               Mode of the question.
  -w, --wait_time <seconds>       Time in seconds for next question/repeat.
                                  [1<=x<=60]
  -u, --n_repeats <times>         Times to repeat question.  [1<=x<=10]
  -i, --max_intervals <n max>     Max random intervals for the dictation.
                                  [2<=x<=12]
  -x, --n_notes <n notes>         Number of notes for the dictation.
                                  [1<=x<=20]
  -t, --tonic <tonic>             Tonic of the question.
  -o, --octave <octave>           Octave of the question.
  -d, --descending                Whether the question interval is descending.
  -c, --chromatic                 If chosen, question has chromatic notes.
  -n, --n_octaves <n max>         Maximum number of octaves.  [1<=x<=2]
  -v, --valid_intervals <1,2,..>  A comma-separated list without spaces of
                                  valid scale degrees to be chosen for the
                                  question.
  -q, --user_durations <1,0.5,n..>
                                  A comma-separated list without spaces with
                                  PRECISLY 9 floating values. Or 'n' for
                                  default duration.
  -p, --prequestion_method <prequestion_method>
                                  The name of a pre-question method.
  -r, --resolution_method <resolution_method>
                                  The name of a resolution method.
  -h, --help                      Show this message and exit.

  In this exercise birdears will choose some random intervals and create a
  melodic dictation with them. You should play the correct melody on your
  musical instrument.

  Valid values are as follows:

  -m <mode> is one of: major, dorian, phrygian, lydian, mixolydian, minor,
  locrian, r, R

  -t <tonic> is one of: A, A#, Ab, B, Bb, C, C#, D, D#, Db, E, Eb, F, F#, G,
  G#, Gb

  -p <prequestion_method> is one of: none, tonic_only, progression_i_iv_v_i

  -r <resolution_method> is one of: nearest_tonic, repeat_only
```