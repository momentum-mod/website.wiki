# Map
A momentum mod map is one of our core objects. It contains all information about a map, its tracks, creator and much more.
Typescript Example
``` TS
export interface MomentumMap {
  id: number; // The ID of the map in the DB
  name: string; // The name of the map as seen by users 
  type: MomentumMapType; // Surf? Bhop? Ahop? etc..
  hash: string; // ??? (A hash of the map file)
  statusFlag: number; // Has the map been approved?
  createdAt?: string; // When was it created?
  updatedAt?: string; // When was it updated?
  info?: MomentumMapInfo; // ???
  credits?: MapCredit[]; // ???
  thumbnailID?: number; // The ID of the thumbnail
  thumbnail?: MapImage; // The map thumbnail itself
  images?: MapImage[]; // Any other images the map may have
  stats?: MapStats; // ???
  favorites?: MapFavorite[]; // ???
  libraryEntries?: MapLibraryEntry[];
  downloadURL?: string; // A URL to download the map file
  submitterID?: number; // UserID of the submitter of the map
  submitter?: User; // A User Object of the submitter of the map
  tracks?: MapTrack[]; // ???
  mainTrack?: MapTrack; // ???
}
```
C# Example (UNDER CONSTRUCTION)
``` C#
class MomentumMap {
  public long Id { get; set; }
}
```