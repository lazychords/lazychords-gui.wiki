This page presents some definition of the main musical concepts that are used in the project. It cannot be considered as a complete musical course, but it should be enough to cover what is necessary for the project.

## The scale
A note is a continuous sound played on an instrument or sung by someone. It has a length (its duration)
which is a rational number, and a pitch (the frequency of the sound wave). In theory, the frequency could be anything, but in practice, western musics restrict this to a discrete subset of the spectrum.

The reference note is usually the one with frequency 440hz. It is called 'A'. 

From this starting point, we can double or halve the frequency of the note, for example let's consider the note with frequency 220hz. The interval between this note and the reference is called an octave. This amplitude corresponds to the whole range of a musical scale, and that's why this new note is also called 'A'.

Then, we divide each octave in 12 intervals to obtain the whole (chromatic) scale, as follows: if n is the number of the note we want to obtain, its frequency is obtained by the following formula ![](http://www.sciweavers.org/tex2img.php?eq=f%20%3D%202%5E%7Bn%2F12%7D%20%5Ctimes%20440%20%5C%2C%5Ctext%7BHz%7D%5C%2C&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

Here are the names of the note of the (chromatic) scale, along with their frequency in the first octave (starting from the reference note):
* A (440Hz)
* A sharp or B flat (466Hz)
* B or C flat(494Hz)
* B sharp or C (524Hz)
* C sharp or D flat (554Hz)
* D (587Hz)
* D sharp or E flat (622Hz)
* E or F Flat (659Hz)
* E sharp or F (698.5Hz)
* F sharp or G flat (740Hz)
* G (784Hz)
* G sharp or A flat (831Hz)
* A (880Hz)

To be perfectly accurate it as to be noted that the notes that are given the same frequency in this list (for example G sharp and A flat) differ technically of a tiny fraction (barely noticeable for a human ear). This difference as some importance in music theory, but for the purpose of this project, we will consider that this is negligible.

The interval between to consecutive notes of this scale is called a semi-tone. Two semi-tones form a tone.

Usually, in western musics, the whole scale is not used for a given melody. Instead, we use a subset of it, called the diatonic scale.
From a starting note, we have the following sequence of intervals between consecutive notes of a scale:
* 1 tone
* 1 tone
* 1 semi-tone
* 1 tone
* 1 tone
* 1 tone
* 1 semi-tone

This gives a scale with 7 notes. Starting from a 'C', we obtain the most common scale "C, D, E, F, G, A, B"
![](http://upload.wikimedia.org/wikipedia/commons/c/ce/C_major_scale.png)

We can also have a minor scale, which gives some kind of sad mood to the melody. It is obtained with the following intervals:
* 1 tone
* 1 semi-tone
* 1 tone
* 1 tone
* 1 tone
* 1 tone
* 1 semi-tone
The corresponding scale, starting from C, is: "C, D, E flat, F, G, A, B"

A melody usually uses note that belong to a given diatonic scale. Sometimes, though, it can borrow notes that are not contained in the scale (for example a F sharp in the scale starting from C). This "alien" notes are called **accidentals**. 

For a given melody, we must indicate which diatonic scale it is using (ie from which note the scale is starting, and whether it is a major or a minor scale). This indication is called the **key** of the melody. This indication fixes the default note of the scale. For example, if the key is E minor (often written Em), the notes are "E, F sharp, G, A, B, C sharp, D sharp, E". This means that, if there is not counter-indication, any C,F and D of the melody are going to be played sharp.

Sometimes, we refer to the notes through their relative position in the scale, using roman numerals to denote it. For example, in a C major scale, the first degree is denoted I and corresponds to a C, and the fifth, denoted V, corresponds to a G.

## Intervals

For commodity, musicians commonly refer to intervals using names instead of the number of semi-tones it corresponds to. Here is a table of equivalence.
|Number of semitones| Name of the interval |
--------------------|-----------------------
|0 | Perfect unison|
| 1 | Minor second (semi-tone)|
| 2 | Major second (tone)|
| 3 | Minor third |
| 4 | Major third |
| 5 | Perfect fourth|
|6 | Diminished fifth|
| 7 |Perfect fifth |
| 8 |Minor sixth|
| 9 | Major sixth|
| 10 |Minor seventh|
| 11 | Major seventh|
| 12 |Perfect octave|

## Melody

We already talked rather informally of melodies, it is time to give a precise definition of what we call a melody in this project. A melody is a finite sequence
of notes or rests (absence of note). We consider only monophonic melodies (at most one note at a time). The
corresponding sound thereafter is the sequence of notes/silences played one after each other with respect
to their height, duration and the sequence order. 

The duration of each notes and rests is measured in fraction of **beats**, which are the basic unit of time. The **tempo** corresponds to the number of beats that are contained in a minute.
 
A melody is divided into regular **measures** which contain the same number of beats. Each beat can be subdivided, usually in either two (in this case the melody is **binary**) or three (the melody is **ternary**)

## Chords

A chord is basically a set of notes played a the same time. In theory, there are no restrictions on the number of distinct notes it can contain, nor on their nature. In practice, though, we will restrict to a small subset of chords that known to sound well. 

Most often, the chords we are considering contain only three notes (we call them **triads**). Usually it is composed of a base note, then a third (minor or major) and then a fifth (perfect, diminished or augmented). Sometimes, we can add a seventh (minor or major). The chords we obtain that way correspond more or less to the whole range of chords that are used in western melodies.

As an example, we can form a chord starting from a C. We add the major third, E, and the perfect fifth, G. The triad we obtain is called a perfect chord.

The accompaniment of a melody basically consists in a sequence of chords played one after the other. This is called a chord progression.

## Putting it all together

Usually, western musics are composed essentially of a melody and a chord progression. A given chord progression can be played in many different ways, with different rhythms, depending on the style of the music.

The melody is what people tend to remember, but the chord progression is what gives the music its color. Changing the chord progression can have a high impact on the way the music is perceived.

The goal of this project is to generate an accompaniment for the melody provided by the user. The starting point of such a task is to find a good chord progression, that fits the melody and that is internally coherent. We can also try to take into account the style of the music the user wants.

Then, last but no least, we have to find a nice way to play the chord progression along the melody, so that the music is as pleasant to listen to as possible.