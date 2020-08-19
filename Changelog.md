# Release 2.4 (Current Milestone)
## Major changes
- Improved savegame support, now saving weapons, particles, current actor stances and effects ([`e09d3cd`](https://github.com/abc013/WarriorsSnuggery/commit/e09d3cdea4eac8f69c38692c120bcfa34c0d21f8), [`2bdc7eb`](https://github.com/abc013/WarriorsSnuggery/commit/2bdc7ebccf20da6aff63b9424ce76168cf044e89), [`823d621`](https://github.com/abc013/WarriorsSnuggery/commit/823d6210e8986fc0519cb6238bb51b76dfa7e2ac), [`e988c2e`](https://github.com/abc013/WarriorsSnuggery/commit/e988c2e709873cf2e5e52c26f73839ab3626d656), [`5305f5a`](https://github.com/abc013/WarriorsSnuggery/commit/5305f5a131d34cebdf485957b4eb567eab86459e))
## Minor changes
- Fixed stun being annoying ([`183631e`](https://github.com/abc013/WarriorsSnuggery/commit/183631e7bf7d63b27bf0526c8cd97a8dcde7b326))
- Fixed maximum waves getting lower than 1, resulting in no end of the game ([`b5b0b90`](https://github.com/abc013/WarriorsSnuggery/commit/b5b0b9099d12fed9450674edd254bdd1fc2e89b4))
- Allow actors to be hidden in editor selection ([`6432962`](https://github.com/abc013/WarriorsSnuggery/commit/643296242cce98204e7434969db0539dfb92941e))
- Reworked UI backend, which results in better tooltips & selection boxes ([`a929030`](https://github.com/abc013/WarriorsSnuggery/commit/a9290305094e9bb2f0677fa236ce994f49d1e0ac), [`bbd74ff`](https://github.com/abc013/WarriorsSnuggery/commit/bbd74ff731a1890415f356ecc5f884c32c9a9f1e))
- Fix a bug in the raytracing physics which was responsible for weapons exploding above things without colliding ([`e86cf42`](https://github.com/abc013/WarriorsSnuggery/commit/e86cf42b028be8784052d6b3e6a2a99a38808e8b))
- Added possibility to modify and vary sprite colors and make use of it ([`6457e2`](https://github.com/abc013/WarriorsSnuggery/commit/6457e294eed5056697385a1e47def39f2d4a5972), [`0f6372e`](https://github.com/abc013/WarriorsSnuggery/commit/0f6372ef8a3d100cd2c62694fe284bae44133d27))

# Release 2.3
### [Download](https://github.com/abc013/WarriorsSnuggery/releases/tag/2.3)
## Major changes
- Added a wave countdown, now giving some time before the waves arrive ([`63bdd87`](https://github.com/abc013/WarriorsSnuggery/commit/63bdd8767fb6abc5d0a798331547b2bfbe99a436), [`3e166c4`](https://github.com/abc013/WarriorsSnuggery/commit/3e166c4086c363d42faf1b21dbb10131612c1f5c))
- Added the actor shop, now making it necessary to buy actors before using them ([`ce3b371`](https://github.com/abc013/WarriorsSnuggery/commit/ce3b371154cdf4939652de74c941ecdd032f62de), [`bbf8bab`](https://github.com/abc013/WarriorsSnuggery/commit/bbf8baba8e9dd2d6a57cceb2340e3f761371960f))
- Added trophies ([`d1d1867`](https://github.com/abc013/WarriorsSnuggery/commit/d1d186768a09db40e9af057705032d098b18c6fe), [`90554b1`](https://github.com/abc013/WarriorsSnuggery/commit/90554b194775f6c6fccb987402a860800b45a0cd), [`b447630`](https://github.com/abc013/WarriorsSnuggery/commit/b447630b5550b6d11363fb8925a18caa441f8593), [`f4529bd`](https://github.com/abc013/WarriorsSnuggery/commit/f4529bda495e0eff8da0318690fe2d15a5c74223))
- Overhauled some game elements and added some new ([`63197d6`](https://github.com/abc013/WarriorsSnuggery/commit/63197d645027c5a471e3545705a61db49ccd8657))
- Added a new playerswitch mechanic, now requiring to wait two seconds before the character is changed ([`951bd9d`](https://github.com/abc013/WarriorsSnuggery/commit/951bd9d69d689b1b0c13aae5aae65b6a89d6ef02), [`287a965`](https://github.com/abc013/WarriorsSnuggery/commit/287a965fb406f334077bc053fddcd612ee71d2e4))
- Added mission scripting, now making it possible to write c# scripts in map types for e.g. missions ([`9e0a76b`](https://github.com/abc013/WarriorsSnuggery/commit/9e0a76bad31ec577f2650d59d76cc670f1d54870), [`82b8795`](https://github.com/abc013/WarriorsSnuggery/commit/82b87954eaaddac9c54d814b6e2266e279121957), [`d58f77b`](https://github.com/abc013/WarriorsSnuggery/commit/d58f77bd0b66c586c282e67b8c5df750c80f49b0), [`97ebb3f`](https://github.com/abc013/WarriorsSnuggery/commit/97ebb3f1af8c3bbcd26924b08e025e2f69449784), [`922ae3a`](https://github.com/abc013/WarriorsSnuggery/commit/922ae3a89c88746915b62fca97fb4c108377860f))
- Improved performance massively, up to 25x faster on large maps ([`c2554da`](https://github.com/abc013/WarriorsSnuggery/commit/c2554da12b59d84464856de52bfcf713016d9788), [`95db84c`](https://github.com/abc013/WarriorsSnuggery/commit/95db84cc7bfaac54337e9a96ebbaea02219c636e), [`9b3ae56`](https://github.com/abc013/WarriorsSnuggery/commit/9b3ae56944e6108007ef0d4e268fa6c7d092a0c8))
- Added a load of new sounds and ways to use them ([`7330f08`](https://github.com/abc013/WarriorsSnuggery/commit/7330f08b1e3cc627afc8cd64f55c65167cc01809), [`f91fce7`](https://github.com/abc013/WarriorsSnuggery/commit/f91fce73231f3714ad3baa2489dba96c7e141273), [`6ac429c`](https://github.com/abc013/WarriorsSnuggery/commit/6ac429c6f2f8c4404b87bb92a79a79200b2b437e), [`6b8cecc`](https://github.com/abc013/WarriorsSnuggery/commit/6b8cecc5a17d6cf7c61537625311160b9e5263b3), [`0f9f3d3`](https://github.com/abc013/WarriorsSnuggery/commit/0f9f3d3b79b06d011604e772d9c3ca101810dec5), [`b25571d`](https://github.com/abc013/WarriorsSnuggery/commit/b25571de9e9354c1c1d9998df53d7219560bdb22), [`4cb7df4`](https://github.com/abc013/WarriorsSnuggery/commit/4cb7df4c3375d15769a4abc1e023161a11f179e8), [`531e4cd`](https://github.com/abc013/WarriorsSnuggery/commit/531e4cda49630c67c340b90690cdfd844b582548))
## Minor changes
- Added an arrow pointing to the enemy after idling/searching a bit for it ([`92b8ed2`](https://github.com/abc013/WarriorsSnuggery/commit/92b8ed29b1810e984092387448adebde2adff12d), [`eb8954e`](https://github.com/abc013/WarriorsSnuggery/commit/eb8954e7bb470860643aae0aa3919e83c8192198))
- Edited the spell shop a bit ([`07cfad1`](https://github.com/abc013/WarriorsSnuggery/commit/07cfad1dc4c45d08151f01cfd4b38f0cad873b9e))
- Fixed editor not recognizing the cursor on the UI, thus making it annoying to scroll and place things ([`fd32b40`](https://github.com/abc013/WarriorsSnuggery/commit/fd32b407141d5d2b1bd96eed50696c8c3036c347))
- Added more [[command line arguments]] ([`ce04852`](https://github.com/abc013/WarriorsSnuggery/commit/ce04852c693055772392dccc3251fb3e0f3c3b14))
- Improved visuals of water ([`9058863`](https://github.com/abc013/WarriorsSnuggery/commit/9058863583495f92f30e89ce64b65984f6ec896d))
- Fix player movement being inaccurate when pressing multiple keys ([`9af23a3`](https://github.com/abc013/WarriorsSnuggery/commit/9af23a3f53ce5ee76c1c8438676736e3c3ae8618))
- Fix that savegames don't save any shroud information of other teams ([`e4e8ce7`](https://github.com/abc013/WarriorsSnuggery/commit/e4e8ce7b1a415734d28b12df95d44c9256797152))
- Unlock the camera while being in editor mode ([`c4dbeed`](https://github.com/abc013/WarriorsSnuggery/commit/c4dbeed7dce616c6afa6c529e69892071be18912))
- Make the `waves` mode work properly with saves ([`6d69d78`](https://github.com/abc013/WarriorsSnuggery/commit/6d69d788c3a378e3789ce6695054d9a1d022e383))
- Refactored code and project files, also optimize memory use and vertex cache ([`44ac694`](https://github.com/abc013/WarriorsSnuggery/commit/44ac6941da28f534a6fc50114125f27f481899da), [`9368e85`](https://github.com/abc013/WarriorsSnuggery/commit/9368e85d8d0098fea9f7c851ec7631a4eac5e6f3), [`24d9114`](https://github.com/abc013/WarriorsSnuggery/commit/24d9114c8343c694a261d677ba9530aace3e32f7), [`95a34de`](https://github.com/abc013/WarriorsSnuggery/commit/95a34de34ad6d3bb24014fc06dd7c490d39a910f), [`95a34de`](https://github.com/abc013/WarriorsSnuggery/commit/95a34de34ad6d3bb24014fc06dd7c490d39a910f), [`ef1f23e`](https://github.com/abc013/WarriorsSnuggery/commit/ef1f23e21ee65ebd0b9689ad1c4523db9149f701), [`ef1f23e`](https://github.com/abc013/WarriorsSnuggery/commit/ef1f23e21ee65ebd0b9689ad1c4523db9149f701), [`840ecb2`](https://github.com/abc013/WarriorsSnuggery/commit/840ecb2e4259bdd1fbb729384abf509f0266c5e2), [`2df5800`](https://github.com/abc013/WarriorsSnuggery/commit/2df5800bad301f52dbee15f4f280440b2f77c9f0), [`04c3306`](https://github.com/abc013/WarriorsSnuggery/commit/04c330604d66bad657fd51aeeb1d7454e543bd22))
- Added `damagerange` modifier to Spells for warheads ([`91ec07f`](https://github.com/abc013/WarriorsSnuggery/commit/91ec07f43e6024238f59bedc70813c795f49b114))
- Modified and redesigned the tutorial, also adding a script to it ([`b2ad453`](https://github.com/abc013/WarriorsSnuggery/commit/b2ad4539c874d1819a6768dfaeee447205bcf89f))
- Added configurable visibility boxes, needed for visibility calculations ([`1874150`](https://github.com/abc013/WarriorsSnuggery/commit/187415098e984fe47bc7e1fc881f71735ab9c147))
- Removed unnecessary OpenAL-Soft reference ([`2d31034`](https://github.com/abc013/WarriorsSnuggery/commit/2d310347748c822689db87bc80878f7a2e80f968))
- Added a new `V-Sync` setting and removed the unused antialiasing option ([`77f2dd4`](https://github.com/abc013/WarriorsSnuggery/commit/77f2dd4133023cddf6bf31984875553d9c76dc8b))

# Release 2.2
### [Download](https://github.com/abc013/WarriorsSnuggery/releases/tag/2.2)
## Major changes
- Added sounds to the game and various ways to use them ([`20cec50`](https://github.com/abc013/WarriorsSnuggery/commit/20cec50861fe62503abdca72dc2035b4b498c5e5), [`282857b`](https://github.com/abc013/WarriorsSnuggery/commit/282857bee3a9502dca22ccaa8029bea44912446c), [`a77f920`](https://github.com/abc013/WarriorsSnuggery/commit/a77f92058291c5c720249cdbd12ba8b19ab6765d), [`64b463e`](https://github.com/abc013/WarriorsSnuggery/commit/64b463ec239fb16ab249cfb79dc1f5f7d3ebec36), [`d6039cc`](https://github.com/abc013/WarriorsSnuggery/commit/d6039cc9223714067fb04274c01e8b51ac6240e4), [`d965fe7`](https://github.com/abc013/WarriorsSnuggery/commit/d965fe7941c9596eca583a77800cc98e91b28df7), [`1b69a88`](https://github.com/abc013/WarriorsSnuggery/commit/1b69a888561d9bdf53a0c635c1029b13e251fad8), [`58ecb10`](https://github.com/abc013/WarriorsSnuggery/commit/58ecb10f469fe0643c914d0e131bffdec7331dc2), [`5f88dfe`](https://github.com/abc013/WarriorsSnuggery/commit/5f88dfef71f734e16011af8b4d05e6167c8491d3))
- Reworked the user interface for better experience ([`df7d3f9`](https://github.com/abc013/WarriorsSnuggery/commit/df7d3f9b8c5a2d4e73fe195144e83d52bb7a91bc), [`4f03af3`](https://github.com/abc013/WarriorsSnuggery/commit/4f03af30b8437bfe76df90304df5bf8a1b571b63), [`bc2721e`](https://github.com/abc013/WarriorsSnuggery/commit/bc2721e629673c6c64357b2c0ed280df93a90347), [`9c09d69`](https://github.com/abc013/WarriorsSnuggery/commit/9c09d696c63c3bfd2b71b822519a5ac896a2cecf), [`b555501`](https://github.com/abc013/WarriorsSnuggery/commit/b555501399cc51faa05f9e13a4fa1b54c39fcdbf))
- Changed the "Find Exit" mode: A key must now be found to open the exit ([`7faa6b4`](https://github.com/abc013/WarriorsSnuggery/commit/7faa6b443f923e7035f33526982d15c617a3722b))
- Added Support for various `ParticleSpawner` types ([`b4834d1`](https://github.com/abc013/WarriorsSnuggery/commit/b4834d1470063625fafe691ffc7a22aafd3d127a))
- Migrated project to .NET Core and raised the minimum bar of GL, now at GL 3.2 ([`4b4fb5a`](https://github.com/abc013/WarriorsSnuggery/commit/4b4fb5af8262dcadd48d7d72e9ceca1bb6cb5a1b), [`a075267`](https://github.com/abc013/WarriorsSnuggery/commit/a075267f129fdf876e95051c543e1d341de1dbac), [`5adf763`](https://github.com/abc013/WarriorsSnuggery/commit/5adf7631d5a235d60375627988fc8c73f826d39a) and many more)
- Added `NearbyWalls` parameter to walls, adding the possibility to define wall ends ([`d4ca9b8`](https://github.com/abc013/WarriorsSnuggery/commit/d4ca9b85bfa7bd91ce1adbafac6a24a75b268587), [`7374fbe`](https://github.com/abc013/WarriorsSnuggery/commit/7374fbe4b0ddae780702e817722b797fa8ecb51f), [`0164a32`](https://github.com/abc013/WarriorsSnuggery/commit/0164a32b48b5f1ab77faad86af6d52e3876b0d2e), [`69c7667`](https://github.com/abc013/WarriorsSnuggery/commit/69c7667f62b4c4131d901f9a00fe23f09d8d90f2), [`61aa84e`](https://github.com/abc013/WarriorsSnuggery/commit/61aa84e06a5ab911ddf3e25ddd0eddf14e53b984))
## Minor changes
- Fixed crashing key bindings screen ([`bc2721e`](https://github.com/abc013/WarriorsSnuggery/commit/bc2721e629673c6c64357b2c0ed280df93a90347))
- Removed bleeding edge textures ([`eea9fbc`](https://github.com/abc013/WarriorsSnuggery/commit/eea9fbcfcfa6f1547066aa025d8739912c1917e4), [`c627152`](https://github.com/abc013/WarriorsSnuggery/commit/c62715242e55be8c589385d3314ff9817cedcddb))
- Added `SoundType` to the documentation ([`8b0ae93`](https://github.com/abc013/WarriorsSnuggery/commit/8b0ae939014e22dd9d9a45c4b9d76b0804719003))
- Disabled the ability to collect HP or mana although being health / total mana already completely filled up ([`be51381`](https://github.com/abc013/WarriorsSnuggery/commit/be513816f9a807e5dcfb3e9479fe59f1a8840b25))
- Removed small slimes and poison eggs from the enemy list, now letting the player win without killing those ([`f6db94a`](https://github.com/abc013/WarriorsSnuggery/commit/f6db94a9b324ee8ab43a48a83a8b1fd73cb0a38e), [`c27c4b3`](https://github.com/abc013/WarriorsSnuggery/commit/c27c4b36f405712ba3f4e30a75e523f7c1468777))
- Unified `SpawnOnDeath`, `SpawnOnDamage`, `SpawnOnIdle` and `SpawnOnMove` to a single trait called `Spawn` ([`f29dc5c`](https://github.com/abc013/WarriorsSnuggery/commit/f29dc5ca71e48684de68355338d3694ba98d25a8))
- Fixed a bug when firing a beam and an object that is in the opposite direction blocks it ([`2eb9daf`](https://github.com/abc013/WarriorsSnuggery/commit/2eb9daf147c96a5c8babd1aadfa309c8fce338cb))
- Adjusted some weapon and actor values ([`b34de1c`](https://github.com/abc013/WarriorsSnuggery/commit/b34de1c441f66cf161107a76d8c0ccdcfaa00164))
- Added terrain damage ([`f3c5bd1`](https://github.com/abc013/WarriorsSnuggery/commit/f3c5bd1fd1f0bc94fd5f123642754c055a16e32b))
- Fixed a crash when map dimensions are only 1x1 ([`6a194f9`](https://github.com/abc013/WarriorsSnuggery/commit/6a194f91cee88c1223bda818666932119a83d233))
- Fixed a bug when unlocking spells that should not be unlockable ([`5cbb544`](https://github.com/abc013/WarriorsSnuggery/commit/5cbb544380f98c057c17cf52c79f420f2a24de78))
- Improved spelltree appearance ([`055b7ef`](https://github.com/abc013/WarriorsSnuggery/commit/055b7ef6c6e0a6a1db440944ed55cd6b8d0ea76c), [`b3b4310`](https://github.com/abc013/WarriorsSnuggery/commit/b3b431049b7402901e4c6fce8fcaff2034e87015))
- Let camera positioning also use height ([`904770c`](https://github.com/abc013/WarriorsSnuggery/commit/904770c6bd281546e5ffbc1aa3648f87c0369cd8))
- Added command line arguments: `-no-fullscreen` and `-new-settings` ([`2749e77`](https://github.com/abc013/WarriorsSnuggery/commit/2749e77cb274d0e51143529254dd15a5d0948647))
- Make patrols and waves more dependent on difficulty ([`c36deb9`](https://github.com/abc013/WarriorsSnuggery/commit/c36deb9b7d4817d5089b6c6dbf9976663430e9d6))
- Fixed circle rendering ([`41b997a`](https://github.com/abc013/WarriorsSnuggery/commit/41b997a57a54474b65e32a11bc65f8ae14f0e921))
- Added splash damage for instantHit projectiles and nerfed shadowrunner ([`8aca6f2`](https://github.com/abc013/WarriorsSnuggery/commit/8aca6f2e27650e03ea0b215f7f2448cc3f52ba6d))
- Fixed bots not attacking the player automatically in `WAVES`-mode ([`c27c4b3`](https://github.com/abc013/WarriorsSnuggery/commit/c27c4b36f405712ba3f4e30a75e523f7c1468777))
- Fixed playing speed of animations being different on different screens ([`0cd60b0`](https://github.com/abc013/WarriorsSnuggery/commit/0cd60b0ee2dba5e8df9128f9bdd0218a6e1bf8c8))
- Added more options to Spells ([`5f88dfe`](https://github.com/abc013/WarriorsSnuggery/commit/5f88dfef71f734e16011af8b4d05e6167c8491d3))
- Fixed that no spread damage existed when firing against walls ([`322621b`](https://github.com/abc013/WarriorsSnuggery/commit/322621b0781331d0c938a2888b22fd5e64e986ba))
- Added hardcore mode, basically deleting your save when dead ([`47a476f`](https://github.com/abc013/WarriorsSnuggery/commit/47a476f45e4662e510e80b3589a7cf98d21151f1))
- Added Beamweapon movement speed ([`786604b`](https://github.com/abc013/WarriorsSnuggery/commit/786604bef26268d63b6d196c6bf587da7c4a35c9))
- Fixed walls taking no damage ([`a15b073`](https://github.com/abc013/WarriorsSnuggery/commit/a15b0736135441a729b442618ea4341e839e20e1))
- Added the conditions `SlightDamage` and `HeavyDamage` for further health control ([`3ccdd18`](https://github.com/abc013/WarriorsSnuggery/commit/3ccdd18cad61268e1a11e6a58d41f23b15d94460))

# Release 2.1
### [Download](https://github.com/abc013/WarriorsSnuggery/releases/tag/2.1)
## Major changes
- Updated headquarters ([`a4c5ecf`](https://github.com/abc013/WarriorsSnuggery/commit/a4c5ecfa242b7eb81b33b0fcb926fbcbb26fa2a8))
- Added a ton of new pieces and improved random maps ([`d1771c0`](https://github.com/abc013/WarriorsSnuggery/commit/d1771c050f2c72c64c10d49e8cc5e54a8e5740ca))
- Added new actors or redesigned old ones and improved hitpoint-damage balance and other gameplay-related stuff ([`8c03676`](https://github.com/abc013/WarriorsSnuggery/commit/8c0367608fc792d0eb9341e67a1b37b23692c089), [`aaaf24c`](https://github.com/abc013/WarriorsSnuggery/commit/aaaf24c41140ccec60aa370d88545c1d22ccd489), [`9d3c0ab`](https://github.com/abc013/WarriorsSnuggery/commit/9d3c0ab6f7382c09e3818e83e3fa5916d72eb745), [`5c52670`](https://github.com/abc013/WarriorsSnuggery/commit/5c5267065199032ad551ebe8195a534d027de80e), [`a4c5ecf`](https://github.com/abc013/WarriorsSnuggery/commit/a4c5ecfa242b7eb81b33b0fcb926fbcbb26fa2a8))
## Minor changes
- Improved UI to show logo on startup and display maximum waves as well as screenshot info ([`f106ca6`](https://github.com/abc013/WarriorsSnuggery/commit/f106ca68d3eb2f99efd9da340a198c7c67c7aa5e))
- Added terrain overlays ([`68e8b76`](https://github.com/abc013/WarriorsSnuggery/commit/68e8b7622cef0d6c324f5f6aec6ba2c8969d7260))
- Implemented a new screenshot function (`ctrl`+`p`), screenshots will be saved in the `logs` folder ([`c4bead4`](https://github.com/abc013/WarriorsSnuggery/commit/c4bead41afc7001ff8dd7b2e40653d63a0d0a225))
- Improved some map generators, now taking map size into account ([`f0b4a73`](https://github.com/abc013/WarriorsSnuggery/commit/f0b4a731be5c0f1dc6ef532697ce955ffd2e79b2))
- Improved functionality of CollectablePart ([`60c2954`](https://github.com/abc013/WarriorsSnuggery/commit/60c2954c6935389835b4ed0c7f59d1963f0f45db))
- Fixed some crashes ([`4809e17`](https://github.com/abc013/WarriorsSnuggery/commit/4809e17da288561426c15080aee338fdefa2bd39), [`b699b4d`](https://github.com/abc013/WarriorsSnuggery/commit/b699b4ddfa85184d197d3def6c092e19b954d2a3), [`dd0946d`](https://github.com/abc013/WarriorsSnuggery/commit/dd0946ddfcedcbe07171e4b1d0d244146bde3d4c), [`2a4ca6c`](https://github.com/abc013/WarriorsSnuggery/commit/2a4ca6c36b2f5828654385171742f035914ea9ea), [`91c5067`](https://github.com/abc013/WarriorsSnuggery/commit/91c5067fe83540a32c67e57983c24e5f7aab5b4c))
- Performance and memory optimizations ([`dfe6636`](https://github.com/abc013/WarriorsSnuggery/commit/dfe6636a3fa444324df0f38b04355b138e06d48a), [`2ac8c2b`](https://github.com/abc013/WarriorsSnuggery/commit/2ac8c2bd8eddb56ab8aaeea9266dc3c26477685c), [`64a0089`](https://github.com/abc013/WarriorsSnuggery/commit/64a0089eb6318830bdc5b21adb3d2acd6621e0bf), [`12c4de9`](https://github.com/abc013/WarriorsSnuggery/commit/12c4de9ed1ce33766f0d17f2053ecab664b9e1d5), [`bc1799a`](https://github.com/abc013/WarriorsSnuggery/commit/bc1799a0bcb9ca943d9c6fc28f1bb9afe4831507), [`80bf01a`](https://github.com/abc013/WarriorsSnuggery/commit/80bf01a58d31c3a74dce8f5538d4359114338549), [`aae8faa`](https://github.com/abc013/WarriorsSnuggery/commit/aae8faabc9e86ee967721f3e3abf49887d1ed138), [`67ae93c`](https://github.com/abc013/WarriorsSnuggery/commit/67ae93cd669af2a73f818afcdc52e5559a0d6cc4), [`32522dd`](https://github.com/abc013/WarriorsSnuggery/commit/32522dd183369c34ea2b34281371343ecb269260))
- Improved text input, now supporting many more characters and preventing some crashes ([`0f2cce4`](https://github.com/abc013/WarriorsSnuggery/commit/0f2cce45e08dc3cc7849d8df0ac49e60ace833bb), [`60c665f`](https://github.com/abc013/WarriorsSnuggery/commit/60c665f8067b752c9476aa8c69ec6d69f60ad40c))
- Floats now use points instead of commas for decimal separator ([`5ae54aa`](https://github.com/abc013/WarriorsSnuggery/commit/5ae54aa46175412c3f3186360c1f9398f5cafe48))
- Implemented support for falloff curves ([`70ad977`](https://github.com/abc013/WarriorsSnuggery/commit/70ad9778730fa5427c1cb82783c6c5265683c7c9), [`b64df52`](https://github.com/abc013/WarriorsSnuggery/commit/b64df52c56c4120e97c00d4eb5d73f14a95cdc67))
- Add possibility for instantly dissolving smudge ([`6fcbe13`](https://github.com/abc013/WarriorsSnuggery/commit/6fcbe139f8a7682d2647c35c16cfda55a22931e0))

# Release 2.0
### [Download](https://github.com/abc013/WarriorsSnuggery/releases/tag/r1.0)
## Major changes
- Improved Bot behavior, making multiple behaviors possible ([`eedd7f4`](https://github.com/abc013/WarriorsSnuggery/commit/eedd7f4192b106743684135a29ff7fa5c4ebcc93), [`8900540`](https://github.com/abc013/WarriorsSnuggery/commit/8900540a4088ef9b8ebb381a1bfdacb118e15fd0), [`2a7e0dc`](https://github.com/abc013/WarriorsSnuggery/commit/2a7e0dc57c842ba60a0e4738324aa30e82825cc2))
- Added the possibility to push actors ([`650bf10`](https://github.com/abc013/WarriorsSnuggery/commit/650bf107f8aa025cf5a63ff38bd2ab8c942e5ea0)) via Warheads ([`368c65c`](https://github.com/abc013/WarriorsSnuggery/commit/368c65c98700c0a4bfeb6c23c708ada8ba87a446))
- Added selector for the actor bar, which can be used while pressing the `shift`-key ([`c01d426`](https://github.com/abc013/WarriorsSnuggery/commit/c01d42692c9ff32dcf64641d280a972d9984e848))
- Game now autotargets actors, which can be deactivated by pressing the left shift key while attacking ([`9c87c40`](https://github.com/abc013/WarriorsSnuggery/commit/9c87c403c1460ab230915d9b1b36dfb09583c1e5), [`408824f`](https://github.com/abc013/WarriorsSnuggery/commit/408824f8657eefadb2c5672de69e20418e873a5b), [`fa5d2d4`](https://github.com/abc013/WarriorsSnuggery/commit/fa5d2d49e10f6af161d350ca3cf5883dee633657))
- Reworked Weapons ([`a1a571a`](https://github.com/abc013/WarriorsSnuggery/commit/a1a571aab7d83c28878e54893f9f845036c3fa15), [`0e4a6ea`](https://github.com/abc013/WarriorsSnuggery/commit/0e4a6ea4a930a3db1cd30e17c8363fb34e91b8ab), [`59250a0`](https://github.com/abc013/WarriorsSnuggery/commit/59250a0eedf0b8ea2c3caba358c39fe5612204b8), [`bf52778`](https://github.com/abc013/WarriorsSnuggery/commit/bf5277829861abec20a19941d1aaa419af88b919), [`e458a29`](https://github.com/abc013/WarriorsSnuggery/commit/e458a29b167d8109276bc58d52f24ffe1b3561b0), [`30aa6f7`](https://github.com/abc013/WarriorsSnuggery/commit/30aa6f729ae5ac73819f63665888a1eb410918ec), [`df18593`](https://github.com/abc013/WarriorsSnuggery/commit/df185934b9d5436ee3f7e6da115cab1f05a61ea0))
- Added Weapon 3D collision logic ([`886d986`](https://github.com/abc013/WarriorsSnuggery/commit/886d986812f8a7c5d5022f2eaf17eba4778b317e), [`44c0bec`](https://github.com/abc013/WarriorsSnuggery/commit/44c0bec863b57e401fd93de2ade6030b2004629b))
- Added wall health and damage, let them show their damagestate as well ([`f2d5d77`](https://github.com/abc013/WarriorsSnuggery/commit/f2d5d77ba705d67e620189c121fb926feb86fec6))
- Reworked settings tab to show volume sliders ([`775b54c`](https://github.com/abc013/WarriorsSnuggery/commit/775b54c95b6aedae47718c908eda876848599855), [`8480810`](https://github.com/abc013/WarriorsSnuggery/commit/84808100e1f2131094e2818ff9ae731a253ec465))
- Added several more conditions ([`9bc8675`](https://github.com/abc013/WarriorsSnuggery/commit/9bc8675979567f87adca9c553bbb433c42fe6978))
## Minor changes
- Added separate music folder, making it possible to add custom music ([`b2f9d53`](https://github.com/abc013/WarriorsSnuggery/commit/b2f9d53e12fe29ef1499d37050d6d3b6ab41506a))
- Make the shroud disappear smoothly ([`88952e2`](https://github.com/abc013/WarriorsSnuggery/commit/88952e299bc8be52aab9eb805ce7edbc39f39c7c))
- Overhaul editor UI, now explaining the functionality of buttons ([`70557fc`](https://github.com/abc013/WarriorsSnuggery/commit/70557fcfa0c1b2179846262a647d36ef3cf54152), [`b9dca27`](https://github.com/abc013/WarriorsSnuggery/commit/b9dca27aedd57d420abb207734dc623770f532dd))
- Removed `Part@`-prefix before parts. However, it is possible to add names to parts by putting it into a suffix like `Part@Name`([`4c85631`](https://github.com/abc013/WarriorsSnuggery/commit/4c85631210bd0a23f3673d41c7cae720a7d0a277))
- Restructured the project a bit, making the settings.yaml (former WS.yaml) removable ([`7b8e786`](https://github.com/abc013/WarriorsSnuggery/commit/7b8e786693ff0c717542a8fbde7e639665b60ea2), [`55a5297`](https://github.com/abc013/WarriorsSnuggery/commit/55a52975aef8a42a1e58f4d82e2424fafd74d194))
- Added new stuff ([`ea09b68`](https://github.com/abc013/WarriorsSnuggery/commit/ea09b68c9cf0510e41924badac8053e62c3bc142))
- Rewrote GL render system to gain huge performance improvements ([`28e9341`](https://github.com/abc013/WarriorsSnuggery/commit/28e93419121ae7d75a2a83ca73e99ad814e7d2e4), [`d7af339`](https://github.com/abc013/WarriorsSnuggery/commit/d7af339cbd5242a0023536a2d8dc6c72fee72bce), [`05a8a17`](https://github.com/abc013/WarriorsSnuggery/commit/05a8a17e567b6ef7548c36168a80ec193900a174), [`9d28b80`](https://github.com/abc013/WarriorsSnuggery/commit/9d28b80b4850b280063f5738844aab889a7cb25a), [`abc15d8`](https://github.com/abc013/WarriorsSnuggery/commit/abc15d8ecc06010e385e69b7b8ab23e119b8705e) and others)
- Improved performance ([`f52f14c`](https://github.com/abc013/WarriorsSnuggery/commit/f52f14c354295574b4b8f12c41b9ff3a43e4c8ec), [`972f677`](https://github.com/abc013/WarriorsSnuggery/commit/972f67790bef300f57322f528136f6ae5ac5212a), [`3b28286`](https://github.com/abc013/WarriorsSnuggery/commit/3b282863babf3eeaec34888aeb90c2365f11848c))
- Fixed issues with the UI in window ratios other than 16/9 ([`8a32f7d`](https://github.com/abc013/WarriorsSnuggery/commit/8a32f7deaa9f855c68fae65e1dca95302ec035e4))
- Damage no longer spreads over walls ([`47ded95`](https://github.com/abc013/WarriorsSnuggery/commit/47ded95f06b75c61409c37f3c2f32899c20e2cdb))
- Added Smudgelayer which allows smudge to stay longer ([`8112e1b`](https://github.com/abc013/WarriorsSnuggery/commit/8112e1b7b76bf1a6b574b7dc12e5d9eb028262b8))
- Player is able to see the targeted actor ([`33a51ea`](https://github.com/abc013/WarriorsSnuggery/commit/33a51ea3a89d383339ca13ae4d30664551e1c8ce))
- Fixed visibility of objects spawning at the edge of the map ([`48b6502`](https://github.com/abc013/WarriorsSnuggery/commit/48b6502c124049e7358805a0d6061aaf12cc2f0d))
- Made far shadows slightly visible ([`ae1e931`](https://github.com/abc013/WarriorsSnuggery/commit/ae1e9316558a13fdd940482d633187b35eb3ef2a))
- Removed the modding guide ([`277f54b`](https://github.com/abc013/WarriorsSnuggery/commit/277f54befdf529f897f08285d47d18d85d0c7820))
- Added Beamweapon buildup and cooldown animation possibility ([`05b5a5f`](https://github.com/abc013/WarriorsSnuggery/commit/05b5a5f788b81b4b0c8c9fa360add88c5e13cd44))
- Updated medium and small slimes ([`4f9f0bb`](https://github.com/abc013/WarriorsSnuggery/commit/4f9f0bb6b585cc46da6de55e52c7cbaa9a0fe2c2))
- Fixed that SpawnOnDamage ignores the count parameter ([`b7dd4f6`](https://github.com/abc013/WarriorsSnuggery/commit/b7dd4f6e0f81d8502fae37b37e50beba172aacba))
- Let bot children inherit the target of their parent as well ([`080ff97`](https://github.com/abc013/WarriorsSnuggery/commit/080ff97bf90c406b5ab99c2ced85c9f41f6d1aba))

# Playtest 1.5
### [Download](https://github.com/abc013/WarriorsSnuggery/releases/tag/1.5)
## Major changes
- Make a lot of the environment destroyable and drop loot ([`f39eae9`](https://github.com/abc013/WarriorsSnuggery/commit/f39eae9ccf62bfd0a7324575e166466d551b6e02), [`c27e6b9`](https://github.com/abc013/WarriorsSnuggery/commit/c27e6b9ff7c34da392839c35ce35285bdac37248), [`6c047d8`](https://github.com/abc013/WarriorsSnuggery/commit/6c047d8fca6ed3f764dfeeb677dfd2b0317feffa))
- Added the `WAVES` Gamemode in which the player has to defeat a number of waves before victory ([`e75b303`](https://github.com/abc013/WarriorsSnuggery/commit/e75b303c1fd6c403556762107555449fb00addb3))
- Added sound ([`23bdce3`](https://github.com/abc013/WarriorsSnuggery/commit/23bdce3a3c6c67ca724462abb292f75e81e59103))
- Added raycasting physics ([`c5c4259`](https://github.com/abc013/WarriorsSnuggery/commit/c5c42597ec8b8daf0a0cf461c18fdcbc260b2d08)) and use them for beamweapons ([`0536b46`](https://github.com/abc013/WarriorsSnuggery/commit/0536b4679e942f9b87ae173a7158106656e8dc4d))
- Added a new condition system, making it possible to activate traits on certain conditions based on the actor or the map ([`8c7b556`](https://github.com/abc013/WarriorsSnuggery/commit/8c7b556e1ef3c11aa9cc18f00f5e37c065cf2083)), and is also capable of chaining conditions in `AND` and `OR` expressions ([`bd0c3df`](https://github.com/abc013/WarriorsSnuggery/commit/bd0c3df17d2bb24e9c4beea612d8de34fc5ad5f3))
## Minor changes
- Buffed the actors respective to the changes ([`5a74311`](https://github.com/abc013/WarriorsSnuggery/commit/5a74311a1c85f1feda91264235b6091872cff655))
- Fixed shroud not being updated properly when switching actors ([`6a7eb0b`](https://github.com/abc013/WarriorsSnuggery/commit/6a7eb0b01be4c89b62569eb096e512f2fd51d384))
- Make acceleration instant in most cases ([`795a754`](https://github.com/abc013/WarriorsSnuggery/commit/795a7542640811cfc751aec445537ae424a07132))
- Set the AI search radius to its view ([`e55cf2b`](https://github.com/abc013/WarriorsSnuggery/commit/e55cf2bc4d74185c78074ecc1b44992ebe98f41f))
- Updated some map pieces ([`32e4d58`](https://github.com/abc013/WarriorsSnuggery/commit/32e4d586aae741514ac6a46447252c2119d16207), [`7386ba2`](https://github.com/abc013/WarriorsSnuggery/commit/7386ba2120c1446f47ecc84a78e37b36d05fa236))
- Added moneybags ([`a0c7702`](https://github.com/abc013/WarriorsSnuggery/commit/a0c77020dcf2c59e4a347dcdfdcbd3f0531e3ed7))
- Added a new maptype ([`e2a72b2`](https://github.com/abc013/WarriorsSnuggery/commit/e2a72b2713d2dd6ffa0450d270cfbe8d9fc66a8d))
- Fixed walls appearing too late after discovering them ([`c1b04c4`](https://github.com/abc013/WarriorsSnuggery/commit/c1b04c48ae6d2e9379f13ee87503e95086803a90))
- Fixed a bug in `PatrolGenerator` which is now generating actors all over the map ([`b16fe3a`](https://github.com/abc013/WarriorsSnuggery/commit/b16fe3af4f7064b4cd8538f7f3c2ba8ef8721b29))
- Pieces are now cached, thus reducing loading time ([`ce069dc`](https://github.com/abc013/WarriorsSnuggery/commit/ce069dcf586d0f6c7ceeb20413f3eaa4d6fe2ddf))
- Maps can now be saved anywhere in the maps folders ([`7ff3473`](https://github.com/abc013/WarriorsSnuggery/commit/7ff34737a97a5f1c0ea2fed6be0ad3efa68af35c))

# Playtest 1.5pre
## Important Changes
- Added particle force mechanics
- Redesigned spell system
- Improved rendering system
- Improved texture loading technique
- Readded the modding guide
- Added the documentation generator
- Improved map generation technology
## Full list of Changes
- Added a few unimportant actors
- Fixed PieceGenerator only placing pieces in topleft corner
- Increased minimum map bounds to 32
- Set maximum map bounds to 128
- Fixed terrain sometimes showing borders when it shouldn't
- Fixed that levels are skippable by dying and getting back to the menu instantly
- Added palettes in the misc folder
- Rearranged folders in misc
- Shroud is now saved in savegames as well
- Added new ActionText animation
- Added particleSpawners as a way of creating particles
- Fixed some zoom issues
- Fixed editor placement and removal functions
- Added connections in the spell tree panel to show which spells need to be unlocked for the next one
- Updated to .NET Framework 4.7.2
- Fixed tooltip sometimes flowing out of its bounds
- Made tooltip descriptions more useful
- Zooming now works with control + right clicking
- Scrolling through spells works with the mouse wheel

# Playtest 1.4
## Important Changes
- Added mapsave support (without weapons and particles)
- Redesigned default screen
- Readded physical effects
- Added new actor sprite functionality
- Added rule list generator
- Completed tutorial
- Redesigned map generation
- Added shroud
## Full list of Changes
- Changed map folder system a bit: maps now are a file instead of a directory.
- Added Weapon Height, does not yet physically affect the game
- Buffed Weapons (Open for further suggestions!)
- Added new decision menu sections so deleting a save by accident is not possible anymore
- Fixed some physics problems, physical shapes can now be greater than 4096
- Removed mana weapons
- Completed mapsystem, improved map generation (for detailed change, consider opening the modding guide)
- Made Exceptions for failed trait reading better
- Removed possibility of leaving unsupported/not longer available traits in code
- Scaled debug line size from 2.5px down to 1.0px
- Fixed part of the beam weapon rendering
- Fixed crashing of the beam weapon
- Removed "cam to player" button
- Added zoom to the editor, use with the mouse wheel
- Improved text renderings
- Fixed a GL bug related to the shadow shader
- Game should now generate error logs
- Player does not attack when clicking on UI anymore
- Added new traits, see rules list
- Added new loader feature: @INCLUDE <i>filename</i> on top of the content will now load that particular file as well
- Adjusted some shadows
- Spaces in nodes don't crash the NodeLoader anymore
- Added seed to gamesaves
- Added tooltips

# Playtest 1.3
## Important Changes
- completely reworked part (previously called trait) system, only for actors
- removed objects, those are now replaced by actors
- reworked menu system
- added height collision
- friendly fire and suicide is now deactivated
- added old-game pixeling, can be deactivated in the settings
- game can now be started despite of old graphic versions (is probably going to crash)
- lists of things now can be scrolled in order to access more things
- added physical effects, are deactivated right now (they work, but in a way nobody would expect)
## Full list of Changes
- added tutorial
- added new actors
- added new parts
- added custom cursor
- visual improvement of nearly all textures
- improved visual effects (text)
- text can now be colored (input "Color(r|g|b)", values from 0 to 1)
- added death and kill counter
- added score to the death screen
- improved internal code oversight
- separated mana from characters
- added cheats (find them out yourself / modders: contact me)
- added tick to textures: Sprites now can run simultaneously
- improved piece spawn algorithm
- improved exit distance to spawn
- polished circle-box collision
- fixed minor camera problems
- worldspace is now threedimensional (particles and weapons excluded)
- increased amount of possibilites due to part system changes, e.g. multiple SpawnOnDeath parts
- added small infotext that indicates a successful saving
- improved bot behaviour
- added possibility to change keys ingame
- added shadow shader
- improved savegame system

# Playtest 1.2
- added savegames
- improved main menu, now separated in sections 
- bullets now fly up to the end of the range if nothing was hit
- added new objects
- fixed typing ingame while window was not focused
- fixed being able to see map degenerate at edges of window
- fixed not being able to entirely walk to the edge of the map on the top and left side
- debug overlay now renders above everything
- first level is now a friendly, not automatically generated map
- game can now be closed instantly with Alt+F4
- added Modding Guide (Deprecated)
- added Mana
- added Mana weapons, activate with 'e'
- rearranged main menu
- changed a font to more readable stuff
- improved AI behaviour
- improved visual effects (no smudge in water)
- improved visual effects (trees don't spawn a damage note)
- closed major memory leak
- <b>TESTING</b>: added wall getting transparent when behind it.
- <b>TESTING</b>: added unfinished new Weapon type: Beam

# Playtest 1.1
- improved physics performance
- improved physics: circle collision
- added new main map
- added several new objects
- added new character: the shadow runner
- added new pieces
- spawn is generated in the mid of the map
- moved zoom to the right mouse button
- improved UI
- middle mouse button is now for switching characters
- improved map generation algorithm 
- removed bugs
- added new bugs

# Playtest 1.0
- added ingame-editor
- added start and exit points of maps
- improved physics collision
- added new UI graphics
- improved movement in menus
- added possibility to change player