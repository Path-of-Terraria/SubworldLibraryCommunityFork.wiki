The contracts between Subworld Library and the Community Edition match 1:1 and anything from that library can be found on that wiki: https://github.com/jjohnsnaill/SubworldLibrary

Anything explicitly listed here is in addition to, or an alteration to the existing.

### Current Fixes in Community Edition
* Fixes an issue with invisible players when traversing back from a subworld
* Fixes an issue that was caused by race conditions
* Fixes an issue with sending packets to subworlds that have already been closed.

### Additional Features in Community Edition
* Previous Position Remembering (See below section)

#### Returning Players to Their Previous Position

Subworld Library Community Edition can remember where a player left an opted-in subworld and restore that position when the player returns to the same active instance.

This is useful for:

- Return portals
- Temporary trips back to the overworld
- Hub-and-instance traversal
- Leaving a subworld to manage inventory before continuing

##### Enabling return positions

Override `ReturnToPreviousPosition` in the subworld:

```csharp
using SubworldLibraryCommunityFork;

public class ExampleSubworld : Subworld
{
    public override int Width => 1000;
    public override int Height => 1000;

    public override bool ShouldSave => true;

    public override bool ReturnToPreviousPosition => true;
}