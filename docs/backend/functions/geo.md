# Geographic Mapping

Functions that turn a session's timeline and transcript into a map graph.

1. **Place resolution** groups the location names found in timeline events into
   canonical places, reusing a place's id when it is mentioned again.
2. **Link building** adds travel links in visit order.
3. **Spatial relations** reads phrases such as "Oakwood lies north of Silver Lake" from the
   transcript and adds typed edges: `near`, `inside`, `north_of` and `east_of`
   ("south of" and "west of" are stored as the reversed edge).
4. **Map overrides** applies the DM's saved corrections from `map_overrides.json`
   (renames, merges, splits, connections and relationship tags), so they survive a rebuild.
5. **Place mentions** finds where each place is named in `transcript.json`, so the map can
   jump the recording to that moment.

## Build Map

::: app.functions.geo.build_map

## Place Resolver

::: app.functions.geo.place_resolver

## Link Builder

::: app.functions.geo.link_builder

## Spatial Relations

::: app.functions.geo.spatial_relations

## Map Overrides

::: app.functions.geo.map_overrides

## Place Mentions

::: app.functions.geo.place_mentions
