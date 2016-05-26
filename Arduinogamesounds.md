////////////////////////////////
///////declarations////////////
///////////////////////////////////
#include "pitches.h"
int qN = 50;
int hN = 100;

int trapRoomBeats[10] = {150,200,150,150,750,75,75,75,100,200};
int trapRoomNotes[10] = {NOTE_GS4,NOTE_G4,NOTE_FS4,NOTE_AS4,NOTE_FS4,NOTE_DS4,NOTE_FS4,NOTE_AS4,NOTE_FS4,NOTE_DS4};


int introSongBeats[10] = {500,200,500,200,1500,400,500,705,1025,250};
int introSongNotes[10] = {NOTE_AS5,NOTE_A6,NOTE_AS5,NOTE_B5,NOTE_C6,NOTE_G5,NOTE_A5,NOTE_DS6,NOTE_C6,0};


int monsterRoomBeats[10] = {100,50,100,50,300,100,50,100,50,300};
int monsterRoomNotes[10] = {NOTE_C3,0,NOTE_C3,0,NOTE_DS3,NOTE_C3,0,NOTE_C3,0,NOTE_DS3};


int nothingRoomBeats[10] = {100,200,300,400,500,400,300,200,100,10};
int nothingRoomNotes[10] = {500,600,700,800,900,1000,850,760,540,280};


int youDiedBeats[10] = {200,200,200,200,200,200,200,200,20,2500};
int youDiedNotes[10] = {1000,0,1000,0,1000,724,526,357,0,1000};


int newLevelBeats[10] = {88,90,92,95,98,105,110,125,130,135};
int newLevelNotes[10] = {250,300,400,500,450,250,300,400,500,600};


int rareEncounterBeats[10] = {50,50,50,50,50,50,50,50,50,200};
int rareEncounterNotes[10] = {1000,1505,1000,1500,1000,1475,1000,1440,1000,1390};


int healthRoomBeats[10] = {200,150,250,150,100,200,150,150,125,125};
int healthRoomNotes[10] = {200,0,300,00,1000,0,200,0,600,0};


int takeDamageBeats[10] = {100,75,300,100,75,40,40,40,20,40};
int takeDamageNotes[100] = {540,500,0,540,500,220,220,220,220,0};


int winSongBeats[10] = {100,200,300,100,200,300,100,200,100,100};
int winSongNotes[10] = {100,200,400,100,200,400,100,200,400,600};
/////////////////////////////////////
///////////////////////////////////////
/////////////////////////////////////
// shit why does this not work in a different tab?
/////////////////////////
/////////////////
////////////////////////
////////////////////

int currentSongnotes[10] ={};
int currentSongbeats[10] ={};
int speaker = 8; //speaker connected to pin 8
char incomingByte;   // for incoming serial data
char english; // for using a char to compare to
//String currentSongnotes; // songsnote name array
//String currentSongbeats; // name of song beat array
//String currentSongLen; // name of song length int


void setup() 
{
  Serial.begin(9600); 
}

void loop() 
{
  readinput();
}


void readinput()
{
  if (Serial.available() > 0) 
  {
    // read the incoming byte:
    incomingByte = Serial.read();
   // Serial.print("I received: ");
    //Serial.println(incomingByte);
    switch(char(incomingByte))
    {
      case 't': //trap room
          for(int i = 0 ; i < 10 ; i++ )
        {
          currentSongnotes[i] = trapRoomNotes[i];
          currentSongbeats[i] = trapRoomBeats[i];
        }
        playSong();
        incomingByte = 'q';
        //Serial.println("playing trap room song");
        //tone(8, 1000, 100);
        break;
        
      case 'p': //intro song
        for(int i = 0 ; i < 10 ; i++ )
        {
          currentSongnotes[i] = introSongNotes[i];
          currentSongbeats[i] = introSongBeats[i];
        }
        playSong();
        playSong();
        incomingByte = 'q';
        break;
        
      case 'm': //monster room
        for(int i = 0 ; i < 10 ; i++ )
        {
          currentSongnotes[i] = monsterRoomNotes[i];
          currentSongbeats[i] = monsterRoomBeats[i];
        } 
        playSong();
        playSong();
        playSong(); 
        incomingByte = 'q';
        break;
        
      case 'k': // you die (are killed)
        for(int i = 0 ; i < 10 ; i++ )
        {
          currentSongnotes[i] = youDiedNotes[i];
          currentSongbeats[i] = youDiedBeats[i];
        }
        playSong();
        incomingByte = 'q';
        break;
        
      case 'l': // new level
        for(int i = 0 ; i < 10 ; i++ )
        {
          currentSongnotes[i] = newLevelNotes[i];
          currentSongbeats[i] = newLevelBeats[i];
        }
        playSong();
        incomingByte = 'q';
        break;
        
      case 'r': //rare encounter
        for(int i = 0 ; i < 10 ; i++ )
        {
          currentSongnotes[i] = rareEncounterNotes[i];
          currentSongbeats[i] = rareEncounterBeats[i];
        }
        playSong();
        incomingByte = 'q';
        break;
        
      case 'h':
        for(int i = 0 ; i < 10 ; i++ )
        {
          currentSongnotes[i] = healthRoomNotes[i];
          currentSongbeats[i] = healthRoomBeats[i];
        }
        playSong();
        incomingByte = 'q';
        break;

      case 'w':
        for(int i = 0 ; i < 10 ; i++ )
        {
          currentSongnotes[i] = winSongNotes[i];
          currentSongbeats[i] = winSongBeats[i];
        }
        playSong();
        incomingByte = 'q';
        break;

      case 'd': // take damage
        for(int i = 0 ; i < 10 ; i++ )
        {
          currentSongnotes[i] = takeDamageNotes[i];
          currentSongbeats[i] = takeDamageBeats[i];
        }
        playSong();
        incomingByte = 'q';
        break;

      default:
        //tone(8, 444,20);
        delay(200);
        //tone(8, 444,20);
        delay(200);
        //tone(8, 444,20);
        delay(200);
        incomingByte = 'q';
        break;
    }   
  }
}

void playSong()
{
  for(int tmp = 0; tmp < 10; tmp++ )
  {
    //Serial.println("playing song");
    tone(speaker, currentSongnotes[tmp], currentSongbeats[tmp]);
    delay(currentSongbeats[tmp]+2);
  }
  incomingByte = 'q';
}
/*************************************************
 * Public Constants
 *************************************************/

#define NOTE_B0  31
#define NOTE_C1  33
#define NOTE_CS1 35
#define NOTE_D1  37
#define NOTE_DS1 39
#define NOTE_E1  41
#define NOTE_F1  44
#define NOTE_FS1 46
#define NOTE_G1  49
#define NOTE_GS1 52
#define NOTE_A1  55
#define NOTE_AS1 58
#define NOTE_B1  62
#define NOTE_C2  65
#define NOTE_CS2 69
#define NOTE_D2  73
#define NOTE_DS2 78
#define NOTE_E2  82
#define NOTE_F2  87
#define NOTE_FS2 93
#define NOTE_G2  98
#define NOTE_GS2 104
#define NOTE_A2  110
#define NOTE_AS2 117
#define NOTE_B2  123
#define NOTE_C3  131
#define NOTE_CS3 139
#define NOTE_D3  147
#define NOTE_DS3 156
#define NOTE_E3  165
#define NOTE_F3  175
#define NOTE_FS3 185
#define NOTE_G3  196
#define NOTE_GS3 208
#define NOTE_A3  220
#define NOTE_AS3 233
#define NOTE_B3  247
#define NOTE_C4  262
#define NOTE_CS4 277
#define NOTE_D4  294
#define NOTE_DS4 311
#define NOTE_E4  330
#define NOTE_F4  349
#define NOTE_FS4 370
#define NOTE_G4  392
#define NOTE_GS4 415
#define NOTE_A4  440
#define NOTE_AS4 466
#define NOTE_B4  494
#define NOTE_C5  523
#define NOTE_CS5 554
#define NOTE_D5  587
#define NOTE_DS5 622
#define NOTE_E5  659
#define NOTE_F5  698
#define NOTE_FS5 740
#define NOTE_G5  784
#define NOTE_GS5 831
#define NOTE_A5  880
#define NOTE_AS5 932
#define NOTE_B5  988
#define NOTE_C6  1047
#define NOTE_CS6 1109
#define NOTE_D6  1175
#define NOTE_DS6 1245
#define NOTE_E6  1319
#define NOTE_F6  1397
#define NOTE_FS6 1480
#define NOTE_G6  1568
#define NOTE_GS6 1661
#define NOTE_A6  1760
#define NOTE_AS6 1865
#define NOTE_B6  1976
#define NOTE_C7  2093
#define NOTE_CS7 2217
#define NOTE_D7  2349
#define NOTE_DS7 2489
#define NOTE_E7  2637
#define NOTE_F7  2794
#define NOTE_FS7 2960
#define NOTE_G7  3136
#define NOTE_GS7 3322
#define NOTE_A7  3520
#define NOTE_AS7 3729
#define NOTE_B7  3951
#define NOTE_C8  4186
#define NOTE_CS8 4435
#define NOTE_D8  4699
#define NOTE_DS8 4978


/*
int trapRoomBeats[30] = {};
int trapRoomNotes[30] = {};
int introSongBeats[30] = {};
int introSongNotes[30] = {};
int monsterRoomBeats[30] = {};
int monsterRoomNotes[30] = {};
int nothingRoomBeats[30] = {};
int nothingRoomNotes[30] = {};
int youDiedBeats[30] = {};
int youDiedNotes[30] = {};
int newLevelBeats[30] = {};
int newLevelNotes[30] = {};
int rareEncounterBeats[30] = {};
int rareEncounterNotes[30] = {};
int healthRoomBeats[30] = {};
int healthRoomNotes[30] = {};
int takeDamageBeats[30] = {};
int takeDamageNotes[30] = {};
int winSongBeats[30] = {};
int winSongNotes[30] = {};
*/
