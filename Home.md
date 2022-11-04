Welcome to the CO452_JAVA_LEWIS wiki!
# CW1 Assessment: Testing by Lewis Broad

## Introduction
This wiki page is used to display the testing results of the CW1 assessment where I have attempted to create a song list app with different functions in JAVA.

## Song List App
This is a basic console application that will emulate the main features of a music streaming service such as Spotify. The basic application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played. In addition to this, the song list app should be able to display the songs over a specified play count and allow the user to add and delete their own songs.
  
## Main Features
The application has the following features:
1. Add a new song to the list of songs
2. Remove a new song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays

## Testing

### Main Menu
![Main Menu Screenshot](https://github.com/LewisBroad/CO452_JAVA_LEWIS/blob/main/images/main%20menu.jpg)

### Main Menu Print All Songs
![Print All Songs Screenshot](https://github.com/LewisBroad/CO452_JAVA_LEWIS/blob/main/images/All%20Songs.jpg)

### Add Song
![Add Song Screenshot](https://github.com/LewisBroad/CO452_JAVA_LEWIS/blob/main/images/Add%20Song.jpg)

### Delete Song
![Delete Song Screenshot](https://github.com/LewisBroad/CO452_JAVA_LEWIS/blob/main/images/Deleting%20a%20song.jpg)

### Print Top Songs
![Print Top Songs Screenshot](https://github.com/LewisBroad/CO452_JAVA_LEWIS/blob/main/images/Top%20Songs.jpg)

### Black Box Tests on Menu Choice

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song called | asks for the users input three times as expected |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song called | Asks for the user to choose a song to delete and removes it from the list |
| Menu Choice | choice = 3 | Print All Song Called | Print All called | Prints all songs in the list as expected |
| Menu Choice | choice = 4 | List Top Songs | List Top Songs Called | The user inputs a number and uses that to display songs with a higher count |
| Menu Choice | choice = 5 | Quit App | Displays the table again. On 2nd try it quits the program | Unsure why it doesn't quit the first time around |
| Menu Choice | choice = 0 | Error Message | Displays the table again | and try again |
| Menu Choice | choice = 6 | Error Message | Displays the table again | and try again |
| Menu Choice | choice = "one" | Error Message | "That is not a valid integer number!" | and try again |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="ocean eyes"<br/>artist="Billie Eilish"<br/>plays=974696999 | Song added | Song was added to the list | Working is intended |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | "Coast" | Coast removed from song list | Song removed  | Song is removed from the list. |
| Remove Song | "cost" | Error Message | "song could not be found" Moves on  | Continues with the code after not finding the song |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All Songs | choice = 3 | 10 Songs Printed | All 10 Songs Printed | Working as intended.  |
| Print Top Songs | plays = 100000000 | 6 Songs Printed | 6 Songs Printed  | All songs over the inputted play count were printed  |
| Print Top Songs | plays = 0 | 10 Songs Printed | 10 Songs Printed  | All songs above 0. All printed  |
| Print Top Songs | plays = 2000000000 | 0 Songs Printed | 0 Songs Printed  | No song above 2 billion. None printed  |

## Evaluation

1. Limitation | The quit app choice has to be selected twice for it to close the application.
2. Improvement | Have the numbers printed with commas.
3. Extension | Have the songs sorted in order by the number of plays.
4. Extension | Give songs an ID number to easily identify them.
5. Improvement | Have a better way to print the songs. For example, in a table.

