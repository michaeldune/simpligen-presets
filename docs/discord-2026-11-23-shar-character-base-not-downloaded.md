Thanks for both fixes. On the base presets: it's the second kind. The pack is installed, but its models aren't downloaded.

What I saw: list_character_presets lists simpligen-character-base:simpligen-character-base (SimpliGen Character Base) among its 14 base presets. Its pack file and preview are in the presets folder, but its model files were never downloaded on this PC. The entry has no field saying it isn't ready, so an agent can't tell it apart from the 13 that are. Picking it as the base preset failed straight away with "needs model files that aren't downloaded yet". That was in the Tutorial 15 run on 1.90.0, and on 1.92.1 tonight it's still in the list, with nothing marking it as not downloaded.

Either of these would have been enough for the agent: a ready or downloaded flag on each entry, or leaving local-only entries out when their models aren't there. It does have cloud support, so for a cloud run being listed is fine as it is.
