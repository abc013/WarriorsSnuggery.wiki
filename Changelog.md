# Release 2.8 (Current Milestone)
## Major changes
- Implemented weapon bursts ([`f8eaad5`](https://github.com/abc013/WarriorsSnuggery/commit/f8eaad554a4571f56fd6118a740ac322a2636b20), [`f85e3fd`](https://github.com/abc013/WarriorsSnuggery/commit/f85e3fd3088595ee896c57783c2d14777a69436a))
- Improved and reworked the actions system, now being a bit more robust and allowing for death and spawn sprites ([`9538cbd`](https://github.com/abc013/WarriorsSnuggery/commit/9538cbd7bed7b0304f8efe171a336b118be6c45e), [`80ecfdd`](https://github.com/abc013/WarriorsSnuggery/commit/80ecfdd018c2842c7bb8850b01dd4beb786a9c9e), [`c3c6d633`](https://github.com/abc013/WarriorsSnuggery/commit/c3c6d633b2c666814b76818f8eaac0dcff164925), [`67144ce`](https://github.com/abc013/WarriorsSnuggery/commit/67144ce302b62375955f0d1b454d3e32b852f83a), [`34efaeb`](https://github.com/abc013/WarriorsSnuggery/commit/34efaebb2c2036206040716298430c4ce87528c8))
- Improved overall raytracing performance for weapons and movement ([`5931bba`](https://github.com/abc013/WarriorsSnuggery/commit/5931bba031fbcb7dfbfc0de3c33bf2456dc1a855))
- Removed all music from the core game, it will be reintroduced as separate mod package ([`9ee6ec6`](https://github.com/abc013/WarriorsSnuggery/commit/9ee6ec690d73f34a2b1c1a0ad766aeacf7c5c5cb))
- Reworked texture loading and handling, now supporting reversing and custom index animations, and merge `AnimatedSprite` and `Sprite` parts ([`07a9562`](https://github.com/abc013/WarriorsSnuggery/commit/07a956232abd91441026cbebc49cf2a159b5e643), [`0a876cb`](https://github.com/abc013/WarriorsSnuggery/commit/0a876cbf19d44eb280349fa5ea004651655bcf24), [`f2166e2`](https://github.com/abc013/WarriorsSnuggery/commit/f2166e2267863a4fe7e66d766d2a7f5f770936a1), [`b604c2b`](https://github.com/abc013/WarriorsSnuggery/commit/b604c2b70ba62549ead540edce8b366c457734cd), [`cab78fb`](https://github.com/abc013/WarriorsSnuggery/commit/cab78fb8c24ee27b7b734925a6138022203e2c01), [`470c48f`](https://github.com/abc013/WarriorsSnuggery/commit/470c48f30d1021b77228fe4c380451c8215ae8b9), [`4f62d1d`](https://github.com/abc013/WarriorsSnuggery/commit/4f62d1d7ba407738ba71149525400014ef7e33f9), [`adf1342`](https://github.com/abc013/WarriorsSnuggery/commit/adf13422a988fe0612357cc77cc20acd43feee9a))
## Minor changes
- Added armor probability for spell warheads ([`8f7e579`](https://github.com/abc013/WarriorsSnuggery/commit/8f7e5794d0c074ca64ed6c692fd693d97c2861f9))
- Added explosive crate and barrel ([`e0ac04a`](https://github.com/abc013/WarriorsSnuggery/commit/e0ac04ae69df25b5cf49fcb8d6ae3006fcf3423a))
- Added list of mods to every save game ([`35ab113`](https://github.com/abc013/WarriorsSnuggery/commit/35ab113486d2fa0909e7a4f5b02c6b1f14838b38))
- Added new primitive types to reduce confusion in the code ([`92d110d`](https://github.com/abc013/WarriorsSnuggery/commit/92d110dc23b89667f8c779de7eea4b9efeddf3db), [`e4130e9`](https://github.com/abc013/WarriorsSnuggery/commit/e4130e9869b2118563a06cf641bc6ee7325ef446))
- Added terrain particle spawners and use them ([`4176dec`](https://github.com/abc013/WarriorsSnuggery/commit/4176dec14012fa18bc75fb49b58a180ae81a5cff), [`ab3e8f8`](https://github.com/abc013/WarriorsSnuggery/commit/ab3e8f8b2f104e5ae15f3755f5776c5858a38636))
- Added the seamless World border, which is now used in generated maps ([`431107e`](https://github.com/abc013/WarriorsSnuggery/commit/431107ef5ef122bb5019f7ee33126f384e7d170e), [`a36d311`](https://github.com/abc013/WarriorsSnuggery/commit/a36d311701f491ee33b37517671026916869f197))
- Added the `SpawnParticles`-Part, which allows more particle configuration ([`404a421`](https://github.com/abc013/WarriorsSnuggery/commit/404a42104cd580e5a42b61d9b0f5f27a6876d71c))
- Added `-use-monitor` command line argument, see wiki for details ([`cad3ddf`](https://github.com/abc013/WarriorsSnuggery/commit/cad3ddf8b119e0f4231dad533db00bc487a19a37), [`8a7b4ac`](https://github.com/abc013/WarriorsSnuggery/commit/8a7b4acb53c1c879890fcf658dc3fb69c4222bdb))
- Allow more exact specification of actor placement in maps ([`1fdfac2`](https://github.com/abc013/WarriorsSnuggery/commit/1fdfac2b3c6fc592fe6e8a259ef00b750c38396a))
- Allow particles to have initial velocity ([`4c867ae`](https://github.com/abc013/WarriorsSnuggery/commit/4c867ae6d59848857e7a6e005852257a4a157c94))
- Apart from a lot of internal restructuring, the saving has also been overhauled, greatly decreasing maintenance efforts and increasing save state accuracy ([`83fb4e2`](https://github.com/abc013/WarriorsSnuggery/commit/83fb4e222432242a5b36e8ae82d6ebe54c3b54e1), [`0a5974d`](https://github.com/abc013/WarriorsSnuggery/commit/0a5974db43ea381afc4dd3fb8405d94a17f5bcf3), [`f42a0e3`](https://github.com/abc013/WarriorsSnuggery/commit/f42a0e3ba55e5e4c32e249ad28a0405d09690aa1), [`d8ecef6`](https://github.com/abc013/WarriorsSnuggery/commit/d8ecef6bff24843152addfb5aa38b41962be73f7), [`2ad3602`](https://github.com/abc013/WarriorsSnuggery/commit/2ad3602dadb3e4bdf6c13ea353d127e467f1e8e8), [`0d8edc5`](https://github.com/abc013/WarriorsSnuggery/commit/0d8edc51284473953b21f68cfc7d23c8214a89bf), [`11a33ba`](https://github.com/abc013/WarriorsSnuggery/commit/11a33ba55d99d932d504352d3a0e90f365e5f4f0), [`dcf2b92`](https://github.com/abc013/WarriorsSnuggery/commit/dcf2b92e6fc8c4348ba08d798b65a3bc87e63be3), [`c10e830`](https://github.com/abc013/WarriorsSnuggery/commit/c10e830c032ca5ae27c90081cf4b515cd9ef66ad), [`01c45e2`](https://github.com/abc013/WarriorsSnuggery/commit/01c45e2569dc02b763570bf16abaaae333181575), [`59235e0`](https://github.com/abc013/WarriorsSnuggery/commit/59235e0d4f29898b5a524b5a773a48af67a09139), [`35d95f1`](https://github.com/abc013/WarriorsSnuggery/commit/35d95f1ada61693adcc17fcce027d16ef7e878d6), [`0f8ba4e`](https://github.com/abc013/WarriorsSnuggery/commit/0f8ba4ed9efb1428e895203269e5d9068bf19243), [`8252917`](https://github.com/abc013/WarriorsSnuggery/commit/82529176b2a0397e6a9f90f6304c907bd33658cf), [`0d1ea94`](https://github.com/abc013/WarriorsSnuggery/commit/0d1ea94afe5ed082fa0db5ab96daaed22a925e5c), [`8e9e435`](https://github.com/abc013/WarriorsSnuggery/commit/8e9e435e248a2d7e90073bfcdb2e16a020816a53), [`b328c71`](https://github.com/abc013/WarriorsSnuggery/commit/b328c71b4e1eb80d3432feb34fd3f1c4c7b9fd54), [`1f58bc1`](https://github.com/abc013/WarriorsSnuggery/commit/1f58bc12135848b9be41e0d9ef3b8dc0028f1124), [`ca6093c`](https://github.com/abc013/WarriorsSnuggery/commit/ca6093c8c91b72cbb54e1d68726e6f746900d6c3))
- Automatically refit screens when resizing game ([`061dc74`](https://github.com/abc013/WarriorsSnuggery/commit/061dc74970215c3ed0f4d8efd11043dba431afcd))
- Cleaned up UI code ([`9480eea`](https://github.com/abc013/WarriorsSnuggery/commit/9480eea4feafeb27825a337eed313e09c5cc19d2), [`3360bca`](https://github.com/abc013/WarriorsSnuggery/commit/3360bca3b68702b36d01fa7b332fcf1df14522d6), [`eb1b51d`](https://github.com/abc013/WarriorsSnuggery/commit/eb1b51df14040ae0b960f5322a9bf0a70d8efd63))
- Dropped support for maps using format 0 and 1 ([`1988c45`](https://github.com/abc013/WarriorsSnuggery/commit/1988c45b576495330d1754ced2b506350a198469))
- Fixed an issue with physics where dead, moving actors would still physically exist ([`cf6ce4d`](https://github.com/abc013/WarriorsSnuggery/commit/cf6ce4d79c61ebb70d04174410593693c756a455))
- Fixed broken particle colors when rendering with shadows ([`27130ee`](https://github.com/abc013/WarriorsSnuggery/commit/27130eeb3c14647cb113340369213f7c6f6b35ac))
- Fixed crash while typing colors into textboxes ([`1c08b65`](https://github.com/abc013/WarriorsSnuggery/commit/1c08b65a7a5e8230cff0f57c2ed038638b30f29a))
- Fixed screenshots being saved incorrectly ([`50bba1f`](https://github.com/abc013/WarriorsSnuggery/commit/50bba1f1c334d03dd04b5db064f9b926de65991b))
- Fixed crash while trying to calculate wall penetration damage ([`09db0e0`](https://github.com/abc013/WarriorsSnuggery/commit/09db0e0503e526b0aeba79e5a0147678363dcb37))
- Fixed crash while trying to save while an actor is spawned ([`b00bd55`](https://github.com/abc013/WarriorsSnuggery/commit/b00bd55cc89efb417a9b722d716b717ca45e5228))
- Improved actor placement algorithm (using a random placement approach) ([`659f31a`](https://github.com/abc013/WarriorsSnuggery/commit/659f31aca71ea1bac2ab89563a2890fe27b2b3fd), [`93359a4`](https://github.com/abc013/WarriorsSnuggery/commit/93359a4b7ca5b0935a96b7566f620d427350f306))
- Improved hideable graphics quality ([`f78fff1`](https://github.com/abc013/WarriorsSnuggery/commit/f78fff10eba99c3418fe00a07e2bd88fc3475cdb))
- Improved pathfinder, which now also takes non-moving actors into consideration ([`f28fd1ff`](https://github.com/abc013/WarriorsSnuggery/commit/f28fd1ff9a9458d87f0909e1f08dd66137f711a2))
- Improved visuals of the game ([`91457f2`](https://github.com/abc013/WarriorsSnuggery/commit/91457f2d80eda7de7254699830a5c650a3faf78b), [`846e195`](https://github.com/abc013/WarriorsSnuggery/commit/846e195aad8418eb09cb0a316c7c46c25a63ffd4), [`3c48a2b`](https://github.com/abc013/WarriorsSnuggery/commit/3c48a2b06431607eaf8cec8c6246bbe6b71a3b6d))
- Incorporate `Height` into `Position` attribute ([`a445bef`](https://github.com/abc013/WarriorsSnuggery/commit/a445beffcc8160110983323d23a05eb5d7e918e9), [`86036c5`](https://github.com/abc013/WarriorsSnuggery/commit/86036c505db9578542d4d4d6b8fb32d255bfa428), [`39a3f13`](https://github.com/abc013/WarriorsSnuggery/commit/39a3f1362999145010a73c0cf2538e1dc15ae03e), [`9c56c33`](https://github.com/abc013/WarriorsSnuggery/commit/9c56c3387561b4f28da2d66d93a6fb1430e5cedd))
- Let neutral weapons also damage neutral actors ([`17fd48c`](https://github.com/abc013/WarriorsSnuggery/commit/17fd48c3765f82f6f5ec065cd821c16cfc785dd1))
- Minor performance improvements across the board ([`ab1c567`](https://github.com/abc013/WarriorsSnuggery/commit/ab1c56703cb5ba1759b11f4ef5695644125fea52), [`31ff12c`](https://github.com/abc013/WarriorsSnuggery/commit/31ff12c923199a8daf7054496f4da475d460e84c), [`4b3c944`](https://github.com/abc013/WarriorsSnuggery/commit/4b3c944b9d0d92dfac4195c845e37597b978d0ac), [`368c8c0`](https://github.com/abc013/WarriorsSnuggery/commit/368c8c0f965182e58e8bc977575f296364baacd6), [`fef3db5`](https://github.com/abc013/WarriorsSnuggery/commit/fef3db53d437f1627fce6756f0571b0ce1a4093a), [`5457380`](https://github.com/abc013/WarriorsSnuggery/commit/54573807593a96849e3d4b57a28a376208f5ed73), [`335d379`](https://github.com/abc013/WarriorsSnuggery/commit/335d37910a46fcba7b30095b820021635f8dbef6))
- Objective modes now have separated code for each objective ([`163d92c`](https://github.com/abc013/WarriorsSnuggery/commit/163d92c9290a708dc4d97280e44910ea88962a39))
- Prevent actors from glitching out of the map ([`6491fe6`](https://github.com/abc013/WarriorsSnuggery/commit/6491fe6ad6ff98568feea67bbbf47271cf491a50))
- Some exceptions are now a lot clearer ([`bc3baa3`](https://github.com/abc013/WarriorsSnuggery/commit/bc3baa3b0c214179dcb6fbcaf9687efaa692c360))
- Updated Framework to .NET7.0 ([`0a627fa`](https://github.com/abc013/WarriorsSnuggery/commit/0a627fac37e0885926f7b22e1951963665116370), [`c3a476f`](https://github.com/abc013/WarriorsSnuggery/commit/c3a476ff751240dd7b9818ce4675ccca0a031658))
- Vary ambience of automatically generated maps ([`5812b7f`](https://github.com/abc013/WarriorsSnuggery/commit/5812b7fa1c93c9204cd1168dee1212b2252beee9))
- Walls are now being properly saved in pieces, not as integer list anymore ([`8df2957`](https://github.com/abc013/WarriorsSnuggery/commit/8df29577e630cf2d948e9879852113cd535a7317))
# Release 2.7
### [Download](https://github.com/abc013/WarriorsSnuggery/releases/tag/2.7)
## Major changes
- Added screenshaking for e.g. explosions ([`fe2b2c5`](https://github.com/abc013/WarriorsSnuggery/commit/b8dae00e913ffb39b20821502282b3ce5fe2b2c5))
- Added "glow-in-the-dark" effects, meaning that sprites aren't affected by global illumination ([`777fb9f`](https://github.com/abc013/WarriorsSnuggery/commit/cb8570f2cabee55b2625c18b638a25690777fb9f), [`a0cb7a0`](https://github.com/abc013/WarriorsSnuggery/commit/9ae00fac7c3cd71d823b7ad1b3abf4314a0cb7a0), [`62b64dd`](https://github.com/abc013/WarriorsSnuggery/commit/6abade951834297282c1483fd8881d39c62b64dd), [`fc788b3`](https://github.com/abc013/WarriorsSnuggery/commit/eb360189eba47a80cfbd1468c6a3ec631fc788b3))
- Added the `Splash` type weapon, as seen on the crab ([`c4aa7f2`](https://github.com/abc013/WarriorsSnuggery/commit/344054c16093111afbf8ddda5c6dae265c4aa7f2))
- Added the `Vampirism` effect, which allows you to heal you by damaging enemies ([`9c68139`](https://github.com/abc013/WarriorsSnuggery/commit/8958c91d29e0399c9a25e53c5d41f08379c68139), [`8e04fc7`](https://github.com/abc013/WarriorsSnuggery/commit/03fb2256e1fafdb7e0e44175eda31811c8e04fc7))
- Added mod support! You can now add your own package of custom rules to override and add new features to the core game. Mods can be chosen ingame ([`114113f`](https://github.com/abc013/WarriorsSnuggery/commit/ee87504a1bf0ebdc29eaac3d6c4813d54114113f), [`345058f`](https://github.com/abc013/WarriorsSnuggery/commit/c77ff19e428b56c96e7e1714681880ab1345058f), [`753ca35`](https://github.com/abc013/WarriorsSnuggery/commit/1e7689e09a9952e6ce9e9536369e56ff8753ca35), [`e425417`](https://github.com/abc013/WarriorsSnuggery/commit/5cf25134161c4e2c4bc7e215ffcd8f0efe425417), [`38f6a4c`](https://github.com/abc013/WarriorsSnuggery/commit/3a2b6156ca0f346be19dc3f7cd3aadda138f6a4c), [`6475a07`](https://github.com/abc013/WarriorsSnuggery/commit/2caa80852271bbc5838e72edfeb8b603e6475a07), [`de68191`](https://github.com/abc013/WarriorsSnuggery/commit/47270f41d47e149572b335086bbe0c6f4de68191), [`9a9c694`](https://github.com/abc013/WarriorsSnuggery/commit/cb3e9286ec471c82ccdcbf6cc26d884dc9a9c694), [`0ba749f`](https://github.com/abc013/WarriorsSnuggery/commit/5b8641b979de7c580ce4b0f21485559200ba749f), [`d71514a`](https://github.com/abc013/WarriorsSnuggery/commit/c4edff43ad17d488e2d535a0ef4087fc1d71514a), [`7d3779b`](https://github.com/abc013/WarriorsSnuggery/commit/dd05f368618123a3d6f261f1f655296ed7d3779b))
- Added new enemy slime types ([`451d770`](https://github.com/abc013/WarriorsSnuggery/commit/e356d497c25014b4cfb03b58b5ede3619451d770))
- Added three example mods: "Enhance Crab", "New Main Map" and "Keep Particles" ([`5352f4c`](https://github.com/abc013/WarriorsSnuggery/commit/f8464a9007034bc4305fce0340d8c4ebb5352f4c), [`6e17672`](https://github.com/abc013/WarriorsSnuggery/commit/43384d51417817fd9ad409f95a2b79b1a6e17672), [`39ea5fb`](https://github.com/abc013/WarriorsSnuggery/commit/b10e68d9397fa21a0155a9789c91b9a0839ea5fb))
- Implemented a brand new lighting system ([`c1b0b5c`](https://github.com/abc013/WarriorsSnuggery/commit/4be8deda70e8b8237bb0f5b3441233a72c1b0b5c), [`e38c993`](https://github.com/abc013/WarriorsSnuggery/commit/9d2f9d2805de31c99de96e4f84312c42ce38c993), [`3bde8c6`](https://github.com/abc013/WarriorsSnuggery/commit/3886f3c5ded9a5a6162afefb08a97a7273bde8c6), [`e892a91`](https://github.com/abc013/WarriorsSnuggery/commit/692d71eda0fd4168525e23ec58005069de892a91))
- Moved the core game rules and contents into its own folder `core` and reorder a bit ([`83cda0d`](https://github.com/abc013/WarriorsSnuggery/commit/d2287c79cd2b5f48d2d7a49ef8274dbe283cda0d))
- Refactored and improved rule system: It is now possible to override and remove rules from other files. Rules are now loaded in the specified order. Exceptions point to the origin of the rule. Nodes have to be unique by name and specification now. ([`a7a0abb`](https://github.com/abc013/WarriorsSnuggery/commit/855c1f1222a91161fc93fa6f8a13e11a1a7a0abb), [`016a8b1`](https://github.com/abc013/WarriorsSnuggery/commit/c0cc05578c4ac7980832507db4ebe853c016a8b1), [`5ebd47d`](https://github.com/abc013/WarriorsSnuggery/commit/c7a6a7502b7764bc1a8bb16d44c79c4d95ebd47d), [`7565379`](https://github.com/abc013/WarriorsSnuggery/commit/1c64673121bd62cc9d595e6772dd1a8ea7565379), [`0cbeeba`](https://github.com/abc013/WarriorsSnuggery/commit/8342585137c83ee5c8fca603bed8cbcd80cbeeba), [`ae83443`](https://github.com/abc013/WarriorsSnuggery/commit/4e782055bb24ee772ad6c5e8e8fa75a59ae83443))
## Minor changes
- Added ability to reload scripts while being ingame. A command line argument `-reload-scripts` was added for that purpose ([`26dfdc5`](https://github.com/abc013/WarriorsSnuggery/commit/77ce50db75b8aea3d8a3f483203d7424b26dfdc5))
- Added a hotkey `Alt+R` to instantly reload current level ([`7932b54`](https://github.com/abc013/WarriorsSnuggery/commit/a9f10c2cf8e7010fda6b3875a1b492feb7932b54))
- Added BronzeBuzzard to the game credits. Yes, I'll work on gameplay later. ([`17f91db`](https://github.com/abc013/WarriorsSnuggery/commit/83fdb52e81204a23d22abc668349030aa17f91db))
- Added new actors to the game, such as flowers and the mana tree. ([`83581fb`](https://github.com/abc013/WarriorsSnuggery/commit/541e87cba3e09d2b0bc7d460534424cb783581fb), [`352e13b`](https://github.com/abc013/WarriorsSnuggery/commit/c929819c1db8bf0565afaea72d6560590352e13b))
- Added `StickToGround` to particles ([`21b5c6e`](https://github.com/abc013/WarriorsSnuggery/commit/c30f4de0af4b957e62e28dc4a0cbdd28f21b5c6e))
- Added "Soft Loading" for pieces. If actor types are missing, they are now ignored ([`11b67fa`](https://github.com/abc013/WarriorsSnuggery/commit/94283d5957c7092901ee3de237279a35211b67fa))
- Added wall debris particles ([`1b6f453`](https://github.com/abc013/WarriorsSnuggery/commit/ca02eaa9d96492c481d5285ee84c58ae41b6f453))
- Cancel active spells on player switch and prevent them from being activated during a player switch event ([`b05a55d`](https://github.com/abc013/WarriorsSnuggery/commit/545480b8e1842a298b9c6692368162052b05a55d), [`d1e7fd2`](https://github.com/abc013/WarriorsSnuggery/commit/b6d3f8b1c656f73aa75f72fabf5281f44d1e7fd2))
- Disable pausing game when defocusing window while in developer mode ([`9e3d88a`](https://github.com/abc013/WarriorsSnuggery/commit/95c4c64672d1660416f0e4a78ef7f26789e3d88a))
- Fixed a crash when trying to execute the game from a different directory than the game directory ([`5e1b961`](https://github.com/abc013/WarriorsSnuggery/commit/a21020537efdada7ac6b51b1357dd90ad5e1b961))
- Fixed key not being reset for new level ([`eec07b34`](https://github.com/abc013/WarriorsSnuggery/commit/11ab5ea58b756cf4f1667c4ab7bddc5beec07b34))
- Fixed unwanted level increase when leaving mainmenu ([`48ae5ea`](https://github.com/abc013/WarriorsSnuggery/commit/09ed5e881abe6033bf9ec8caa51bb79e848ae5ea))
- Fixed wrong beam sprite rotation calculations ([`f62ad70`](https://github.com/abc013/WarriorsSnuggery/commit/b1dd230b095f07890769ab8b9512ee2edf62ad70))
- Fixed party mode not returning to normal ambience when being deactivated ([`e811782`](https://github.com/abc013/WarriorsSnuggery/commit/b3df2784afec04831002f28660e3ea8f0e811782))
- Fixed pathfinder not having all valid paths ([`37391c5`](https://github.com/abc013/WarriorsSnuggery/commit/55bc0333419ebdbf99a406daa793402d137391c5))
- Fixed physics sometimes not correctly despawning ([`64bd080`](https://github.com/abc013/WarriorsSnuggery/commit/d0c35977bae2022c36ff3bd3fed58176f64bd080))
- Fixed placement of actors on map borders if rasterization is enabled ([`1442a4c`](https://github.com/abc013/WarriorsSnuggery/commit/3aa9ca32da8fa1450ad9084be6791a0da1442a4c))
- Improved balancing of weapons, health and behavior of enemies ([`f1184ee`](https://github.com/abc013/WarriorsSnuggery/commit/903ed851caec2d619a9961f9d2e502b9df1184ee), [`e6a1420`](https://github.com/abc013/WarriorsSnuggery/commit/56738560350fbc26bd748cc299b891591e6a1420), [`b01ce8b`](https://github.com/abc013/WarriorsSnuggery/commit/e3decda73c43c244bbe61ba3394ff6f57b01ce8b), [`ab6d88f`](https://github.com/abc013/WarriorsSnuggery/commit/43e959b8650367728c08d46ae03d16875ab6d88f))
- Improved `Magic` weapon type and use it ([`42a911c`](https://github.com/abc013/WarriorsSnuggery/commit/df4afa86e4e1e748ef9915dabdf690aab42a911c))
- Improved Map-generation regarding new enemies and mana sources ([`a0a9e5a`](https://github.com/abc013/WarriorsSnuggery/commit/6988eb5f6c6510c2f21397c29f27fa844a0a9e5a), [`49e3c79`](https://github.com/abc013/WarriorsSnuggery/commit/bb03688ce042fe198ec751d18797e1c0549e3c79))
- Improved `Save` and `Load` screens visual appearance ([`5c561d7`](https://github.com/abc013/WarriorsSnuggery/commit/b49d949734e51b69231d27fbd63e46d105c561d7))
- Improved savegame not saving ambience and weather ([`6f1af72`](https://github.com/abc013/WarriorsSnuggery/commit/e9c9935396d1f3e22ec5c13e024e4f06c6f1af72))
- Improved slider tooltip values to not only display a range from `0` to `1`, but different ones like percentages ([`1875891`](https://github.com/abc013/WarriorsSnuggery/commit/de9be227c05aca6b1423bfeb46bb910391875891))
- Improved smudge to be more visible ([`8a7ea74`](https://github.com/abc013/WarriorsSnuggery/commit/388682ddee63b9bcab22f3d6790911a9f8a7ea74))
- Lock spell descriptions ingame while not bought ([`5c386d7`](https://github.com/abc013/WarriorsSnuggery/commit/6bc5a5e1a6c145a2427746613b5e9809d5c386d7))
- Made FPS and TPS calculations more stable ([`c717ef0`](https://github.com/abc013/WarriorsSnuggery/commit/c3f514dbbfc70171ef24a89ad6142d2cbc717ef0))
- Merged `Spell` into `Effect` ([`5a9ca4d`](https://github.com/abc013/WarriorsSnuggery/commit/dc40a9bd039d104f55bab710ed4a165d95a9ca4d), [`b19ca3c`](https://github.com/abc013/WarriorsSnuggery/commit/f37249d00baedd7806a97486e5820b087b19ca3c), [`a4ad79e`](https://github.com/abc013/WarriorsSnuggery/commit/8889e1e2d27a35a1c5afc08051fdb1e80a4ad79e), [`24010b5`](https://github.com/abc013/WarriorsSnuggery/commit/a390ab8d2b18d26598c2b7f2c62c5afb724010b5), [`78d87ed`](https://github.com/abc013/WarriorsSnuggery/commit/06482a63038fdb0474fceb91d4ce3705678d87ed), [`0604bf3`](https://github.com/abc013/WarriorsSnuggery/commit/09deef1dee4d4bec46c1e6fccb08a8b510604bf3), [`4ff3fc8`](https://github.com/abc013/WarriorsSnuggery/commit/296752bc45d7e0ffef4adedd7ed8d4bc84ff3fc8), [`610b36d1`](https://github.com/abc013/WarriorsSnuggery/commit/943b83560fa097f27cb26d77c6eea3b3610b36d1))
- Prevent crashing when log files are not accessable, print to console instead ([`bdf62bb`](https://github.com/abc013/WarriorsSnuggery/commit/7e242d78c8577f9a9f3add53b7e692f69bdf62bb))
- Refactored text rendering ([`e168f93`](https://github.com/abc013/WarriorsSnuggery/commit/c4fb285fc138345db709dea17d565bc5ae168f93), [`1fb0cc6`](https://github.com/abc013/WarriorsSnuggery/commit/f60ef32ec5372654f290b77d4de8750e11fb0cc6), [`13ea6ea`](https://github.com/abc013/WarriorsSnuggery/commit/8a3fbc9db99b6034c2a35ae23e068340013ea6ea), [`af537aa`](https://github.com/abc013/WarriorsSnuggery/commit/2ed5628f69a8dab531f0a4fdcbdc340baaf537aa), [`f5079b5`](https://github.com/abc013/WarriorsSnuggery/commit/526d7fcceffa0372462fa88eac49787ecf5079b5))
- Removed name input from new game screens, since it's unnecessary ([`fb5e3aa`](https://github.com/abc013/WarriorsSnuggery/commit/d4dd11f0d849b6f5266310907e784aea8fb5e3aa))
- Replaced Font `Pixel` with `QuinqueFive` ([`769c982`](https://github.com/abc013/WarriorsSnuggery/commit/6f520a4e364390c483b3ea519ca83f9dc769c982))
- Scale down Particles when disappearing ([`13959f0`](https://github.com/abc013/WarriorsSnuggery/commit/27fd65f8577ba088d9bb375acf55f3e8f13959f0))
# Release 2.6
### [Download](https://github.com/abc013/WarriorsSnuggery/releases/tag/2.6)
## Major changes
- Added a pathfinder which improves bot behavior when following the player ([`b8fa040`](https://github.com/abc013/WarriorsSnuggery/commit/b8fa0405f7c13ff2a54fe3cf4e6864e5f7dcd36f), [`1e361a4`](https://github.com/abc013/WarriorsSnuggery/commit/1e361a4eb7d59952f4cc3b9b4e519c1e08632c0a), [`06e0c50`](https://github.com/abc013/WarriorsSnuggery/commit/06e0c50e6af82a6f5fa2b2a9ec31f1ba4e85ca28), [`6e4edef`](https://github.com/abc013/WarriorsSnuggery/commit/6e4edef09eb526b1adce1ad81cc77872a6fa907d))
- Improved bot behaviors ([`b349bdd`](https://github.com/abc013/WarriorsSnuggery/commit/b349bdd96cffcbcdaf022b8d631e98d046080fcd), [`2a2e970`](https://github.com/abc013/WarriorsSnuggery/commit/2a2e970e44043fd5d7327c63454a9f5fafc057bd))
- Added new music and playback system which plays intense music during battle ([`50e5327`](https://github.com/abc013/WarriorsSnuggery/commit/50e5327c37095532d4b108ca2fa39dc45ff9f293), [`467d0cc`](https://github.com/abc013/WarriorsSnuggery/commit/467d0cc421c9e4a38ccaf35ecbe492de51fcda50), [`4b21549`](https://github.com/abc013/WarriorsSnuggery/commit/4b21549525509dc07868f88155a372fc8cfbcbe3), [`5064a02`](https://github.com/abc013/WarriorsSnuggery/commit/5064a028b99d44ebc93c2a54500dd24424490ef7), [`01dfce9`](https://github.com/abc013/WarriorsSnuggery/commit/01dfce988080c2fba5080925bfeaa1dcd0c00bdb), [`5d78294`](https://github.com/abc013/WarriorsSnuggery/commit/5d782946560a84e773bca141ce04da6599f7565c), [`630cf98`](https://github.com/abc013/WarriorsSnuggery/commit/630cf987dd42ace8e528d8f557099f3737b4465c))
- Added the Ninja ([`00d56b1`](https://github.com/abc013/WarriorsSnuggery/commit/00d56b1864a05d4d35e3b32c1d13599e2134306f))
- Upgrade framework to .NET 6 ([`08ddc45`](https://github.com/abc013/WarriorsSnuggery/commit/08ddc456811de880f0e99a5127824f89bebcf392), [`16adb1ad`](https://github.com/abc013/WarriorsSnuggery/commit/16adb1ad4e92361edc8d910e438df5fc41e72a4c))
- Added 4 brand new tutorials ([`696d5ee`](https://github.com/abc013/WarriorsSnuggery/commit/696d5ee55427adf1c1fa187f6d86fd3fd7768c7e))
## Minor changes
- Allow manual lifting and lowering of flying characters only in developermode ([`0ef2805`](https://github.com/abc013/WarriorsSnuggery/commit/0ef28055aba1b882ef7be4dd5701dc922722c136))
- Set default zoom state to 12 (Before: 16, which was a bit further away) ([`9a47ad6`](https://github.com/abc013/WarriorsSnuggery/commit/9a47ad6fbda600f095e9a28b8fb0102146677ab4))
- Changed camera zoom key to `tab` ([`5bf291d`](https://github.com/abc013/WarriorsSnuggery/commit/5bf291da8a766e5413b6f444e889bf731c79f37c))
- Added support for variable wall texture sizes ([`78cf607`](https://github.com/abc013/WarriorsSnuggery/commit/78cf60776a963fc0ecf17d0fb4cb3f6a511f35bc))
- Renamed some wall attributes to be more straight-forward ([`c22520e`](https://github.com/abc013/WarriorsSnuggery/commit/c22520e9cbefc08d390945a1ecc60f6784c675d4))
- Separate `BotPart` options from the `WorldPart` ([`5836b2a`](https://github.com/abc013/WarriorsSnuggery/commit/5836b2aecf112c3f574dba4eeb0654c6cf80f511))
- Moved `Targetable` out of `WorldPart` into its own part, `TargetablePart` ([`0a1f953`](https://github.com/abc013/WarriorsSnuggery/commit/0a1f9537876653994d236a9e5be0ba9f4c5a6939))
- Moved `PlayerSwitchActor` out of `WorldPart` to `PlayablePart` ([`cc221c8`](https://github.com/abc013/WarriorsSnuggery/commit/cc221c824956ca932d0faad7a7213f222cfb1e1a))
- Moved `Height` options out of `WorldPart` into its own part, `HoverPart` ([`4733c05`](https://github.com/abc013/WarriorsSnuggery/commit/4733c05c085b720b63e8e3a44003107bdded2569))
- Moved `IdleSound` out of `WorldPart` into its own part, `IdleSoundPart` ([`3224859`](https://github.com/abc013/WarriorsSnuggery/commit/32248593502f448251a30c8d222c69596c1d213a))
- Fixed missing program cleanup when exiting the program via the close button ([`0852930`](https://github.com/abc013/WarriorsSnuggery/commit/08529303ccef32eb9f281bc78231454991c20b4b))
- Added separate height acceleration parameter to `ForceWarhead` ([`0fd4bbb`](https://github.com/abc013/WarriorsSnuggery/commit/0fd4bbb8547ce677eb8b5d4429e01323530161da))
- Fixed editor actor team textbox not working ([`a744533`](https://github.com/abc013/WarriorsSnuggery/commit/a744533060143d07fb066cf754919ae0cbd036a0))
- Reworked movement, split `Mobility` into `Mobile` and `Motor` and added friction ([`ac6e89b`](https://github.com/abc013/WarriorsSnuggery/commit/ac6e89b6e30d7b1ca2a17f836c1b5f15dc4834f3), [`a42c192`](https://github.com/abc013/WarriorsSnuggery/commit/a42c192f5ba20e0e00b17098b6dfccfea3dd9037), [`d9542da`](https://github.com/abc013/WarriorsSnuggery/commit/d9542daf2ae41fac518e1c1fb33d5b26124d06da), [`fc18526`](https://github.com/abc013/WarriorsSnuggery/commit/fc185261f935fb1659c70e27c2c3f5c4a7f30118))
- Added possibility to block terrain overlaps with walls ([`10eeba7`](https://github.com/abc013/WarriorsSnuggery/commit/10eeba70481b27897580777fc4a9e3824f1a412e))
- Give patrol spawning more selectable spots ([`1288604`](https://github.com/abc013/WarriorsSnuggery/commit/1288604b600a71c38bb0df0109c1b934432195f9))
- Slightly improve default and start screen UI ([`aec9144`](https://github.com/abc013/WarriorsSnuggery/commit/aec914461004b923b1ba1cd6af89e04d5200dff6), [`07c0c95`](https://github.com/abc013/WarriorsSnuggery/commit/07c0c956832c7667a45b8d6a1d58b2dfd582a223))
- Add glowing border to list selection decoration ([`5dc887e`](https://github.com/abc013/WarriorsSnuggery/commit/5dc887e47c68e4459bb0d608df6402903fefa6d8))
- Add various activation methods for effects and use them ([`9bbaebb`](https://github.com/abc013/WarriorsSnuggery/commit/9bbaebb763dd78b4d646a35687fdcfa43855afc4), [`b590b5b`](https://github.com/abc013/WarriorsSnuggery/commit/b590b5bbff4b9d54628c48ae01534be3ee30f1cb), [`c154184`](https://github.com/abc013/WarriorsSnuggery/commit/c1541842ad9ba02a49416bf2afd229e2c8cbbb1b), [`35fc597`](https://github.com/abc013/WarriorsSnuggery/commit/35fc5970bdb1f9ad5462aea6b196a19ba904285c))
- Improved spell descriptions ([`efce669`](https://github.com/abc013/WarriorsSnuggery/commit/efce66994257beb370cb443626d806fcb6f02802))
- Added ability to invert mouse scroll direction ([`5a650c9`](https://github.com/abc013/WarriorsSnuggery/commit/5a650c9214f38339e4614f4afd79a9991483202e))
- Fixed crash if no audio device has been found ([`86d7fa0`](https://github.com/abc013/WarriorsSnuggery/commit/86d7fa0fb0b9a952822f43f5a64333e91d0b017a))
- Added option to prevent smudge from spawning mid-air ([`141d948`](https://github.com/abc013/WarriorsSnuggery/commit/141d948fc61d2f054369c65d6368887d875b4df3))
- Simplified shader inputs ([`505ae0e`](https://github.com/abc013/WarriorsSnuggery/commit/505ae0e9420d1eea1734f36a1c82654589248170))
- Prevent attack cursor from showing in maps where no weapons are allowed ([`5cadbae`](https://github.com/abc013/WarriorsSnuggery/commit/5cadbaeb4c01e9bcacf3b85baa59f56ccfb741ac))
- Made slimes less visual noisy, annoying and strong ([`c92a26f`](https://github.com/abc013/WarriorsSnuggery/commit/c92a26f69fa1ea7cfd79f8163b7d6fde850bb0fb))
- Fixed crash when trying to switch creature while already switching ([`9a121dd`](https://github.com/abc013/WarriorsSnuggery/commit/9a121dd4c61f651ea37df45ec374240573e1812a))
- Prevent switching to another actor while already switching ([`a29658f`](https://github.com/abc013/WarriorsSnuggery/commit/a29658fea9c960d51fdfc7e68100863783e0eca6))
- Clarify when actors are purchased and how much they cost via actor list ([`8862a5d`](https://github.com/abc013/WarriorsSnuggery/commit/8862a5dd03dbc823e7c341ece6ececebc755067d))
- Improved textures of various pads and boxes and simplify rules ([`3deb41f`](https://github.com/abc013/WarriorsSnuggery/commit/3deb41f9b19184e6c82b85a90434c56eaa5697cc), [`6a33260`](https://github.com/abc013/WarriorsSnuggery/commit/6a33260cf7d6b8e1366aafbdc777ed291d12023e))
- Improved texture sheet usage ([`5baee0e`](https://github.com/abc013/WarriorsSnuggery/commit/5baee0e7d63edc92f01120aaa22ff47ad7443306))
- Cache compiled scripts for faster reloading ([`2b75c08`](https://github.com/abc013/WarriorsSnuggery/commit/2b75c088d9bc3f3e91add20d267b1b423f2c22b2), [`0179f32`](https://github.com/abc013/WarriorsSnuggery/commit/0179f32404650a3ea9f28dc72b17d8bc4202d71f))
- Added mission start/end optical fade in/out ([`8a9327e`](https://github.com/abc013/WarriorsSnuggery/commit/8a9327e50c273d285f06c23d7efd00be92b30a65), [`51dc33b`](https://github.com/abc013/WarriorsSnuggery/commit/51dc33b2d6b9fa5d0f071f09d483e8ded51fecb0), [`679dd76`](https://github.com/abc013/WarriorsSnuggery/commit/679dd764f09460343badcb0dd5c9410ba4eab3e9))
- Added various UI Sounds ([`393b770`](https://github.com/abc013/WarriorsSnuggery/commit/393b7705389e989045a76b4492f62ab58d6a05c4), [`0e76439`](https://github.com/abc013/WarriorsSnuggery/commit/0e7643981b3f51dc1e2071202089fd9d2f5adf56))
- Added win particles ([`e494818`](https://github.com/abc013/WarriorsSnuggery/commit/e494818cab8d7b3f47ee86a0b3df23409ed32243))
- Show mission text in center first ([`8d851bb`](https://github.com/abc013/WarriorsSnuggery/commit/8d851bb3bcd1519e07379dbc1d41ca63603f2a7a), [`f91588c`](https://github.com/abc013/WarriorsSnuggery/commit/f91588cf96969c20bc831fa6545668da95531eb5))
- Fixed bug when converting negative CPos to MPos ([`d48376e`](https://github.com/abc013/WarriorsSnuggery/commit/d48376e18319ae13f2131a3dc37d9f19943f1c62))
- Allow more control over the EnemyArrow (show and hide) ([`d8ebd12`](https://github.com/abc013/WarriorsSnuggery/commit/d8ebd12faaec46088ff6b1580a15a5eaf8dd722d))
- Update terrain borders when adding/removing walls in editor ([`d5087e9`](https://github.com/abc013/WarriorsSnuggery/commit/d5087e97bcfb21aea26cf7d56a56c5d6860d68e2))
- Added an `IncreaseLevel` Modifier to `PortalPart` ([`d96a11e`](https://github.com/abc013/WarriorsSnuggery/commit/d96a11e444cd35f76fc559abfcf1305599c927ab))
- Added rectangular shroud reveal function for scripts ([`8a8c327`](https://github.com/abc013/WarriorsSnuggery/commit/8a8c3272b0523ead50630902a3b2de6a98821b9d))
- Added soulless bot behavior primarily for scripts ([`cf35ff8`](https://github.com/abc013/WarriorsSnuggery/commit/cf35ff8ab4cf27c881d69c67692a0e307d593339))
- Show `MissionText` only in `Campaign` and `Normal` gamemode ([`b4169db`](https://github.com/abc013/WarriorsSnuggery/commit/b4169db200ff384c4dc8ecaec9a61db7652aca5a))
- Display a "shielded" text instead of inflicted damage when an actor with a shield gets attacked ([`21984e8`](https://github.com/abc013/WarriorsSnuggery/commit/21984e89a68d2e32af32a0a7d1e8d33c9b0ba4d3))
- Added another wall type, the iron fence ([`a48bb78`](https://github.com/abc013/WarriorsSnuggery/commit/a48bb7838386acbc284745051d0ab9c12c41e6b0))
- Fix crash when closing the game via the OS close button ([`6a0d2f7`](https://github.com/abc013/WarriorsSnuggery/commit/6a0d2f700cbdc1f24cbaabb9b1d3b495486c5ec9))
- Place mana sources across various pieces ([`39e56df`](https://github.com/abc013/WarriorsSnuggery/commit/39e56df19dd08dd8dc64792199aec0d9856758ac))

# Release 2.5
### [Download](https://github.com/abc013/WarriorsSnuggery/releases/tag/2.5)
## Major changes
- Added a credits screen ([`14eaf65`](https://github.com/abc013/WarriorsSnuggery/commit/14eaf655a78ca8ac9f6811e51922f48f3ce1fbd6))
- Added weather effects ([`6b58847`](https://github.com/abc013/WarriorsSnuggery/commit/6b58847155114a60fea5be3b2d1c6c555211138d))
- Added spell/actor activation keys, using the keyboard numbers ([`3e6157f`](https://github.com/abc013/WarriorsSnuggery/commit/3e6157f99ceb476682fb3fe9e4d6b12c31b7cb64))
- Added multiple life support and a life shop ([`c02108d`](https://github.com/abc013/WarriorsSnuggery/commit/c02108dca28f0f4ef80717d8ff2d74839b5f7bb9), [`d86da3d`](https://github.com/abc013/WarriorsSnuggery/commit/d86da3d0202bd7c728fc159f79203ce5b89e9fa4), [`0e5d47d`](https://github.com/abc013/WarriorsSnuggery/commit/0e5d47d4e6c619f1ef5a8545480155597a35fc7f))
- Added ability to inherit from node trees and to remove specific nodes via using a `-` in front of it. This process will be explained detailled in the wiki ([`fde01d5`](https://github.com/abc013/WarriorsSnuggery/commit/fde01d5bd81d9416057b6d6f7e4b0a3a045bf59c))
- Added messages for story elements ([`1881052`](https://github.com/abc013/WarriorsSnuggery/commit/1881052ebfe9282218d0d109b9aa374c76677a0a))
## Minor changes
- Added ability to disable weapon shadows ([`c390a75`](https://github.com/abc013/WarriorsSnuggery/commit/c390a75de2327514fa25116f53654d9fbbe22d55))
- Fixed maze noisemaps and add Maze level ([`982e207`](https://github.com/abc013/WarriorsSnuggery/commit/982e207b84c39c7a61efb77e05267a9945181ba7))
- Fixed terrain borders behaving weirdly ([`2cf5006`](https://github.com/abc013/WarriorsSnuggery/commit/2cf500600d6b0e44c57f13aa485a0361647971bf))
- Added transfer countdown to all game modes ([`39c461b`](https://github.com/abc013/WarriorsSnuggery/commit/39c461b6a394a6b6a1090ff806d72a6021de0630))
- Improved positioning of tooltips ([`91fa3ac`](https://github.com/abc013/WarriorsSnuggery/commit/91fa3ac857bd92a8306508255a07ebbaa6225492))
- Added instant victory hotkey ([`a2b33dd`](https://github.com/abc013/WarriorsSnuggery/commit/a2b33dd5591bb87535e75773983316a493f75236))
- Improved sheet packing algorithm ([`bfea2fc`](https://github.com/abc013/WarriorsSnuggery/commit/bfea2fc30e470acce179db135c2bdcbdfd30f03e))
- Fixed actor actions and effects ticking in editor ([`a601689`](https://github.com/abc013/WarriorsSnuggery/commit/a60168973fb2c458fdfab341167ef56121eed016))
- Display rasterized position in editor while rasterization is active ([`f9bcf91`](https://github.com/abc013/WarriorsSnuggery/commit/f9bcf91cecefdbb9932d49ba9d63c69db942d7a9))
- Added sounds for effects ([`2e51f8e`](https://github.com/abc013/WarriorsSnuggery/commit/2e51f8e16bdceec12b49fff97217e9d3cf58b57c))
- Hugely improved memory usage on startup ([`7c44f16`](https://github.com/abc013/WarriorsSnuggery/commit/7c44f16518c83769d7b68435df615d3c4506b831))
- Fixed transparency view not working correctly in editor ([`336f030`](https://github.com/abc013/WarriorsSnuggery/commit/336f0308253d69836b16c5061ce027691fee649e))
- Prevent saving over the default save ([`3eee9e0`](https://github.com/abc013/WarriorsSnuggery/commit/3eee9e0e7c6b6a0540d60de1d867def6b3ff6a08))
- Updated the water texture ([`749a917`](https://github.com/abc013/WarriorsSnuggery/commit/749a917a1264a8770972f2c37ef4022d48e777b7))
- Added a command line argument to enable scripts ([`f931815`](https://github.com/abc013/WarriorsSnuggery/commit/f93181529489fd4ae4015436dfcd9fcc3fcdc88b))
- Updated and unified perf and debug logs into one ([`a5d9392`](https://github.com/abc013/WarriorsSnuggery/commit/a5d93925f1f9ed781d0748a96424c131520d9877))
- Implemented thread sleeping for improved CPU usage, disabled by default because of possible lag ([`df200fa`](https://github.com/abc013/WarriorsSnuggery/commit/df200fad706c35eaba4b04a2c7a2e0f30a15d85b))
- Replaced the old 'Papyrus' font with a new one called 'Adventurer' made by Brian J Smith ([`efa3d6b`](https://github.com/abc013/WarriorsSnuggery/commit/efa3d6b3b13ed40e6c189502514a9f044e1fc6d0))
- Prioritize `AND` before `OR` operations in conditions ([`aba0411`](https://github.com/abc013/WarriorsSnuggery/commit/aba041126acf1bf541219e7b8d7aa1331ab59c1e))
- Refactored text offset and scale calculations to improve display but also downscale all texts by factor 2 ([`863d3c0`](https://github.com/abc013/WarriorsSnuggery/commit/863d3c090f8d98185a9fa795c779662234bc5665))
- Added additional 'Specification' for all rule nodes. This will be explained detailled in the wiki ([`49bf83d`](https://github.com/abc013/WarriorsSnuggery/commit/49bf83d8f6e15c423c97e015abe7e365e912a81a))
- Enabled GitHub Actions to check commits and possibly publish builds if requested ([`8b18a91`](https://github.com/abc013/WarriorsSnuggery/commit/8b18a91f4ba6b392ccd314e641de4b8cfc26912d) and following)
- Reworked actions to be more robust and added `start_move` and `end_move` actions ([`cf28bda`](https://github.com/abc013/WarriorsSnuggery/commit/cf28bdaacac4e3c3bdedc2e8fdf0b8b43624d3f7), [`6b2933b`](https://github.com/abc013/WarriorsSnuggery/commit/6b2933be2aedc187c8822d31a8c356c00d7c1c2c), [`ed3abf6`](https://github.com/abc013/WarriorsSnuggery/commit/ed3abf619a347381d9c38e1413e5ff53dd3d1726), [`06d6823`](https://github.com/abc013/WarriorsSnuggery/commit/06d682338d9bca91cf1fd072c4af8274c8997ab3))
- Added inset terrain borders and terrain-based patrol spawn denial ([`cbd981c`](https://github.com/abc013/WarriorsSnuggery/commit/cbd981cc20ee3a7aaedd4e5f3d89af44012ba45d))
- Slightly improved graphics performance ([`2d04d66`](https://github.com/abc013/WarriorsSnuggery/commit/2d04d661206d6386635d3ae66b09587f95b3067c))
- Improved list selection and hover visibility ([`6c7724e`](https://github.com/abc013/WarriorsSnuggery/commit/6c7724e909ba7ee0afd20367e7735ed138725a42), [`7d3d19e`](https://github.com/abc013/WarriorsSnuggery/commit/7d3d19eec287b56f8e3f3c53ebe4c94c38328aba), [`5b1597e`](https://github.com/abc013/WarriorsSnuggery/commit/5b1597e4e37929e81d0be700dfc1f7e931adaf64))
- Improved visibility of spell duration ([`7a6761a`](https://github.com/abc013/WarriorsSnuggery/commit/7a6761a22d577495903bdcf006c9a8b261ed92a6))

# Release 2.4
### [Download](https://github.com/abc013/WarriorsSnuggery/releases/tag/2.4)
## Major changes
- Improved savegame support, now saving weapons, particles, current actor stances and effects ([`e09d3cd`](https://github.com/abc013/WarriorsSnuggery/commit/e09d3cdea4eac8f69c38692c120bcfa34c0d21f8), [`2bdc7eb`](https://github.com/abc013/WarriorsSnuggery/commit/2bdc7ebccf20da6aff63b9424ce76168cf044e89), [`823d621`](https://github.com/abc013/WarriorsSnuggery/commit/823d6210e8986fc0519cb6238bb51b76dfa7e2ac), [`e988c2e`](https://github.com/abc013/WarriorsSnuggery/commit/e988c2e709873cf2e5e52c26f73839ab3626d656), [`5305f5a`](https://github.com/abc013/WarriorsSnuggery/commit/5305f5a131d34cebdf485957b4eb567eab86459e))
- Added physical Armor ([`1481bb0`](https://github.com/abc013/WarriorsSnuggery/commit/1481bb08442054bfb0c862a62ff17eaee8ced64d), [`863dfdf`](https://github.com/abc013/WarriorsSnuggery/commit/863dfdfb10e93e4036309725e70c3d353c895931))
- Overhauled map generation, now supporting noisemaps and definable ranges for terrain generations ([`bb5ea2f`](https://github.com/abc013/WarriorsSnuggery/commit/bb5ea2f36eb32d5e487217a7280f51a140b6f148), [`bb474b8`](https://github.com/abc013/WarriorsSnuggery/commit/bb474b88da2069a45ae0c057fe19a6e778b3b237), [`18cd601`](https://github.com/abc013/WarriorsSnuggery/commit/18cd601862c7ed013005f0c0211e5e94b5b2d651))
- Added more options to `ImportantMapGenerator` for `GameMode`s and `Noisemap`s ([`38c4ff5`](https://github.com/abc013/WarriorsSnuggery/commit/38c4ff577d451d3aed7c4cf9ffaabf52d6615b05))
- Added proper action system, making attack animations functional (pre-attack, during attack and post-attack). Also block walking while firing ([`0d2ecf9`](https://github.com/abc013/WarriorsSnuggery/commit/0d2ecf9edfade737446890b1b9d6d115864674e1), [`3ddbdbe`](https://github.com/abc013/WarriorsSnuggery/commit/3ddbdbe20348e71fd91c8eebbcfc43f0d2510485))
- Added a new human character ([`0862705`](https://github.com/abc013/WarriorsSnuggery/commit/086270532dcc14e9639d531a73e7e8ac5ae898c0))
- Updated runtime from .NET core 3.1 to .NET 5.0 ([`5e8868f`](https://github.com/abc013/WarriorsSnuggery/commit/5e8868fb1a543cebd31380aa658a76d76d5a2e22))
- Added the MIT license ([`a16ee4f`](https://github.com/abc013/WarriorsSnuggery/commit/a16ee4fb21d6540c6f7032db9acaedd96ddf9b38))
- Added shroud raycasting, which means that actors can't see over walls anymore and revealing shroud is more logical ([`24743db`](https://github.com/abc013/WarriorsSnuggery/commit/24743dbc92e9fc132aa6c0c1fff34a212448554d), [`902f2a2`](https://github.com/abc013/WarriorsSnuggery/commit/902f2a2f3f8552b07a5c51e8c0030cbcb646d7b8), [`bd432cb`](https://github.com/abc013/WarriorsSnuggery/commit/bd432cb184e2b31aa924e3e0d5e6e8bc93c7a4de), [`84fc5270`](https://github.com/abc013/WarriorsSnuggery/commit/84fc52704ecb678f96b46424d5dc137b8d2f0f75), [`03498f2`](https://github.com/abc013/WarriorsSnuggery/commit/03498f2a9b75de7e5d4e0f92fb10f25808591449), [`a9c0ff3`](https://github.com/abc013/WarriorsSnuggery/commit/a9c0ff3533b2489b0e6d8849b79f52d8a8768d68), [`24743db`](https://github.com/abc013/WarriorsSnuggery/commit/24743dbc92e9fc132aa6c0c1fff34a212448554d))
- Added more map diversity in addition to a new boss ([`bed7670`](https://github.com/abc013/WarriorsSnuggery/commit/bed7670fbee58a71903533b53da18b58c30ea02b), [`42b052d`](https://github.com/abc013/WarriorsSnuggery/commit/42b052d33e461c1e3cb0112d379efc79c4360782), [`3abde6b`](https://github.com/abc013/WarriorsSnuggery/commit/3abde6b87f2cbf892ec8ba1a4e0a2bfb8b6b0711))
## Minor changes
- Fixed stun being annoying ([`183631e`](https://github.com/abc013/WarriorsSnuggery/commit/183631e7bf7d63b27bf0526c8cd97a8dcde7b326))
- Fixed maximum waves getting lower than 1, resulting in no end of the game ([`b5b0b90`](https://github.com/abc013/WarriorsSnuggery/commit/b5b0b9099d12fed9450674edd254bdd1fc2e89b4))
- Allow actors to be hidden in editor selection ([`6432962`](https://github.com/abc013/WarriorsSnuggery/commit/643296242cce98204e7434969db0539dfb92941e))
- Reworked UI backend, which results in better tooltips & selection boxes ([`a929030`](https://github.com/abc013/WarriorsSnuggery/commit/a9290305094e9bb2f0677fa236ce994f49d1e0ac), [`bbd74ff`](https://github.com/abc013/WarriorsSnuggery/commit/bbd74ff731a1890415f356ecc5f884c32c9a9f1e))
- Fix a bug in the raytracing physics which was responsible for weapons exploding above things without colliding ([`e86cf42`](https://github.com/abc013/WarriorsSnuggery/commit/e86cf42b028be8784052d6b3e6a2a99a38808e8b))
- Added possibility to modify and vary sprite colors and make use of it ([`6457e2`](https://github.com/abc013/WarriorsSnuggery/commit/6457e294eed5056697385a1e47def39f2d4a5972), [`0f6372e`](https://github.com/abc013/WarriorsSnuggery/commit/0f6372ef8a3d100cd2c62694fe284bae44133d27))
- Enumeration options are now auto-generated by the documentation writer ([`5f9f517`](https://github.com/abc013/WarriorsSnuggery/commit/5f9f51775cbe3729cdebcb80401f7a11649f4778))
- Fixed walls not disappearing after destruction ([`8c1a199`](https://github.com/abc013/WarriorsSnuggery/commit/8c1a199e8701131b72a8cc807d89c971211da29d))
- Improved keyboard input methods, fixed duplicate keyboard input in text boxes ([`ce05482`](https://github.com/abc013/WarriorsSnuggery/commit/ce054822bafff85995bb9cb294f4de42c0794df5), [`6e3c4ae`](https://github.com/abc013/WarriorsSnuggery/commit/6e3c4aee849e2a412eae42919a23f34f2302da3a))
- Fixed buggy wall neighborstate calculations ([`bea795e`](https://github.com/abc013/WarriorsSnuggery/commit/bea795e853c06f72481d28fd71ea595ec97765e0))
- Added team parameter to PatrolGenerator ([`c3000ca`](https://github.com/abc013/WarriorsSnuggery/commit/c3000ca1cc6c202b58aaf841eb834da66178736a))
- Improved debug view performance ([`b8a02fd`](https://github.com/abc013/WarriorsSnuggery/commit/b8a02fdb5da423ceb116746e52ee4c539b7cabe9))
- Improved stability when loading custom rules ([`56bf772`](https://github.com/abc013/WarriorsSnuggery/commit/56bf772038e57926e2039882c8bf55351c9d121f))
- Added ability to define pieces with a variable grid size in the GridGenerator ([`90d9587`](https://github.com/abc013/WarriorsSnuggery/commit/90d9587b8dd0c8bd94160e3633c875feed8e1efe))
- Bumped OpenTK version to 4.1 ([`172a948`](https://github.com/abc013/WarriorsSnuggery/commit/172a948184ae846c064816aba099898cc4bbd61c), [`adb6bfe`](https://github.com/abc013/WarriorsSnuggery/commit/adb6bfee1081e432606a62046a0f8ae8d10b2b99))
- Fixed not being able to unpause ([`eb6c58f`](https://github.com/abc013/WarriorsSnuggery/commit/eb6c58ff2afa240cfb73069a1f6752f4d3dd2fcc))
- Moved and renamed `ShootDuration` from Beamweapons into the generic weapons section ([`2d39d7f`](https://github.com/abc013/WarriorsSnuggery/commit/2d39d7f56c604c3cab763091528030f1f0d84c59))
- Improved shroud performance ([`fde16b64`](https://github.com/abc013/WarriorsSnuggery/commit/fde16b64b2456c711e5a609e45c92466f97bb259), [`27bbd1d`](https://github.com/abc013/WarriorsSnuggery/commit/27bbd1da8eb04a204229c73dace39469dc9eea65), [`cdc1e22`](https://github.com/abc013/WarriorsSnuggery/commit/cdc1e22813464b9227dc2d29218272eb25185463), [`7b2583d`](https://github.com/abc013/WarriorsSnuggery/commit/7b2583d3a068cfeef09c62dd1e82b06f0aa530d6), [`f34c1db`](https://github.com/abc013/WarriorsSnuggery/commit/f34c1dbfb4f10447acca80e2b21600e2b3662024), [`d0604aa`](https://github.com/abc013/WarriorsSnuggery/commit/d0604aa12e1027163342dd5cc32706c5b9de770f))
- Split CollectionPart into two more parts: PortalPart (for world changes) and OpenScreenPart (for UI interaction) ([`0152061`](https://github.com/abc013/WarriorsSnuggery/commit/0152061ef85746dd92d65d13797ef93093365de4), [`38d8096`](https://github.com/abc013/WarriorsSnuggery/commit/38d8096549f145b5d82add0300bd9303d4fc2f14))
- Added chat panel for future use ([`ec34871`](https://github.com/abc013/WarriorsSnuggery/commit/ec348710c85c088281b67fd86c21aa57ebdfa17f))
- Add configurable terrain edge and corner scales to further increase performance ([`5400b8f`](https://github.com/abc013/WarriorsSnuggery/commit/5400b8faf44f48c0014fa608ea5456049fc94b3f))
- Increased amount of audio channels for better playback and fix possible audiorelated bug ([`d3380ea`](https://github.com/abc013/WarriorsSnuggery/commit/d3380ea6d0bb6591f5db5316a1883f5e80a40031))
- Improved victory/defeat screen texts ([`2c8c9b6`](https://github.com/abc013/WarriorsSnuggery/commit/2c8c9b62fbb308ef53a11df8564d67ed3f091944))
- Fixed text coloring and prevent use of invalid characters ([`e085765`](https://github.com/abc013/WarriorsSnuggery/commit/e0857655f6be5c144640eb9956ab21dedf143d17), [`76c6d47`](https://github.com/abc013/WarriorsSnuggery/commit/76c6d474d1558e0fcd7a09e75c8ebbbc9041a631))
- Improved overall render performance ([`df99cea`](https://github.com/abc013/WarriorsSnuggery/commit/df99ceabebf61445d084789828bbf49ce1e49fc1))
- Fixed inaccurate movement ([`d0ca73a`](https://github.com/abc013/WarriorsSnuggery/commit/d0ca73afa1ac3fef20800c31a5bec8574530f8b3))
- Disable console when building in release mode ([`af6906a`](https://github.com/abc013/WarriorsSnuggery/commit/af6906ac20bbf030126ace84b6fcc44282d4a44b))
- Added new weapons to slimes ([`f5257b55`](https://github.com/abc013/WarriorsSnuggery/commit/f5257b5583311a89ad7fb8353a91e2086216597a))
- Fixed bots not attacking when changing actor ([`6ec745a`](https://github.com/abc013/WarriorsSnuggery/commit/6ec745a8b4fcee5b46e3cb9bb4e380487c7d7e0b))
- Added option do disable shroud via start arguments ([`5bb587c`](https://github.com/abc013/WarriorsSnuggery/commit/5bb587cd4c51beb6680d2baa7f516856daa547d1))
- Split up `GameMode` and `GameType` to `ObjectiveType`, `MissionType` and `InteractionMode` for better code oversight and understandability ([`83bfa6c`](https://github.com/abc013/WarriorsSnuggery/commit/83bfa6cc647ce21a023ac658931b2e9fd52899bf))
- Simplified `MapInfo`, which means that generators now have their own parent `Generators` and Noisemaps their parent `NoiseMaps` ([`88aa3fb`](https://github.com/abc013/WarriorsSnuggery/commit/88aa3fb3c167ae33beb26823e6557771d0ce10c8))
- Improved the DocWriter in various ways, now being a lot more useful ([`23f2cbb`](https://github.com/abc013/WarriorsSnuggery/commit/23f2cbbf761a138422d61954409837cd91e08749), [`8854649`](https://github.com/abc013/WarriorsSnuggery/commit/88546492ddc0a0538fc9c5d24187a941092fa55f), [`eff790e`](https://github.com/abc013/WarriorsSnuggery/commit/eff790e0a807d786d09cdf7ba9e7fa74e239656d), [`8568838`](https://github.com/abc013/WarriorsSnuggery/commit/85688381e0faf446c62c2b3c1fc3f238f17b5f8d))
- Greatly decreased memory usage for music playback ([`0e7a5a6`](https://github.com/abc013/WarriorsSnuggery/commit/0e7a5a64f129ccc9f50122b51512833b0d6f5270))
- Added a script for the main menu ([`d39aa70`](https://github.com/abc013/WarriorsSnuggery/commit/d39aa70cfe139854adef74dfbbb7030def37c18b))
- Split start screens for normal and story game modes ([`d39aa70`](https://github.com/abc013/WarriorsSnuggery/commit/d39aa70cfe139854adef74dfbbb7030def37c18b))
- Improved plains and stones map types ([`8c8adcb`](https://github.com/abc013/WarriorsSnuggery/commit/8c8adcb16e5750be94c95b701342534d9ee6c87a), [`ab843d1`](https://github.com/abc013/WarriorsSnuggery/commit/ab843d14dd84fd630f3877713c50114f7a240bca))
- Allowed disabled shroud checks to be enabled again ([`26d1491`](https://github.com/abc013/WarriorsSnuggery/commit/26d14914ebba3e85a31f5d3d09fdeea33d5bc9d7))
- Add ability to add multiple effects to one spell and to define spells once and use them multiple times ([`3faf8aa`](https://github.com/abc013/WarriorsSnuggery/commit/3faf8aaf499d515452c280ba6d8ad3046cee50d2))
- Cheats now have to be enabled via settings or command line argument ([`953fd90`](https://github.com/abc013/WarriorsSnuggery/commit/953fd905e766ff371d1fba9c9a969f7042b4366b))
- Renamed `PatrolGenerator` to `PatrolPlacer` and make them an own category ([`7f5178b`](https://github.com/abc013/WarriorsSnuggery/commit/7f5178b2d18a29c294f73a2639cbe7c84e5e4bfc))
- Added a PhysicsType object which saves relevant information ([`3d4113f`](https://github.com/abc013/WarriorsSnuggery/commit/3d4113fc69977575031a314c5593b3aef4faaca2))
- Fixed leaving a level and rejoining it not having the same map type ([`4ab3f38`](https://github.com/abc013/WarriorsSnuggery/commit/4ab3f38ac59e827d8c94bc2539dd109cf1a64388))
- Group bots spawned via `PatrolPlacer`s and let them have a single target ([`372ad6a`](https://github.com/abc013/WarriorsSnuggery/commit/372ad6ade4aca5b1a9c0df93c6f61408216e766e))
- Added predictive aiming for bots, considering the velocity of the target ([`6858afb`](https://github.com/abc013/WarriorsSnuggery/commit/6858afb073db00a3ffe384740ffb1d2836c29409))
- Fixed longstanding issue with wrong-colored text ([`9ab31da`](https://github.com/abc013/WarriorsSnuggery/commit/9ab31da39bb58fe0b39771cd2d7d7b45a204e4e9))
- Fixed particles always flying on ground when influenced ([`5e8c844`](https://github.com/abc013/WarriorsSnuggery/commit/5e8c844a6e41a98db50bc98bb73beb68d18314b0))
- Fixed pause key being different in pause screen and improve camera lock system switch ([`7e90821`](https://github.com/abc013/WarriorsSnuggery/commit/7e9082104e84ec37ee08f0bd7eedcf7875cea296))
- Use the name of the statistic in the new save screen ([`0e5ca9a`](https://github.com/abc013/WarriorsSnuggery/commit/0e5ca9a1815337a8b2a73c6ef33dc149fc1c751d))
- Added `BeamParticle` and additional values for that ([`93dd69a`](https://github.com/abc013/WarriorsSnuggery/commit/93dd69a58178d6a650fa94c18b3636ada11bc53e))
- Improved game balance ([`0b73147`](https://github.com/abc013/WarriorsSnuggery/commit/0b7314701b64ccf86db6fda98dde8552bf31dea7), [`f8f0d20`](https://github.com/abc013/WarriorsSnuggery/commit/f8f0d2081cc13a30e75139becc743010d2c4b1cb), [`c5f21ef`](https://github.com/abc013/WarriorsSnuggery/commit/c5f21efd46ed82748a48e9048cd603063fde6180), [`807e993`](https://github.com/abc013/WarriorsSnuggery/commit/807e9936bcfd940428c55cc32a1c815394f271d3))
- Improved editor remove and add functions and add more information ([`313710a`](https://github.com/abc013/WarriorsSnuggery/commit/313710ad1ace95c9749a61ad79e4089ea3d14c92))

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
- Fixed player movement being inaccurate when pressing multiple keys ([`9af23a3`](https://github.com/abc013/WarriorsSnuggery/commit/9af23a3f53ce5ee76c1c8438676736e3c3ae8618))
- Fixed savegames not saving any shroud information of other teams ([`e4e8ce7`](https://github.com/abc013/WarriorsSnuggery/commit/e4e8ce7b1a415734d28b12df95d44c9256797152))
- Unlock the camera while being in editor mode ([`c4dbeed`](https://github.com/abc013/WarriorsSnuggery/commit/c4dbeed7dce616c6afa6c529e69892071be18912))
- Made the `waves` mode work properly with saves ([`6d69d78`](https://github.com/abc013/WarriorsSnuggery/commit/6d69d788c3a378e3789ce6695054d9a1d022e383))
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