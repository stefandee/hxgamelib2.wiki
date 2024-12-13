Welcome to the hxgamelib2 wiki!

TODO

Gamelib2 API:
* ISO 639 support (generate language classes from that data);
* language packs should be packed into one file; StringManager should load all and connect them with a language code;
* better integration of the StringManager so that components created after Lang set event dispatch should still take
  into account the current language; also, avoid duplicate/unnecessary calls like first create ui assets, then trigger
  a language change event
  - singleton StringManager?
  - pass StringManager as an instance at Control instance creation? (this allows for fine tuning like system font supported Controls in
  conjunction with embedded fonts Controls? Also, getString method for base Control class?
  - event dispatching (Control will an addEventListener after setting the strMgr)
* update StringTool to handle .xml with a language tags; remove string package concept (obsolete)
* createUI/updateUI should be part of the Control
* GameApp should always be the main project class
  - also find how to manage Singleton for child classes
* disconnect FormDialog behaviour from the display tactics and add it to the microvcl; keep support for it in application (rename to ShowMessage?)
* base CssLabelTactics and CssWrapLabelTactics
* predefined tactics package :)
* global application help (F1 to bring up)?
* global application options form/toolbar (F? to bring up)?
* move form handling into the application/GameApp
* better form management (bringtofront, sendtoback, correlate form controlName with application form hash key, application createForm - like in VCL? - 
  with Type.getClassName for hash key?)
* Stage addEventListener - set as weakreference!!!
* Clock: multiple timers support; obsolete the direct use of simTime, instead create a timer and go with it; 
* Clock: predefined registered timers (SPRITE, GENERIC, GAME, etc?)
* Clock: timer: speed modifier :)
* Clock: timer: sync of ingame timer and ingame sprite timer?
* Clock: really test this class :)
* Sprite simTime clock use? attribute for timer index to use on update?
* SpriteControl: a Control that encloses a Sprite; onEnterFrame event calls sprite.update()!

DONE:
* supported languages for i18n Manager
