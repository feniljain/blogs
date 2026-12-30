---
tech: true
draft: false
slug: 'quirky-sql-query-1'
title: 'Quirky SQL Query: Part 1'
publishedOn: '2026-12-16'
lastEditedOn: '2026-12-16'
---

I describe my day job as staring at SQL queries long enough till it hits me how to make them go brrr (faster). Understandably, some people assume I am a data engineer writing SQL queries and trying to optimize the black box pipeline which has a freshness SLA of 24 hours at this point. Nah, I am the one making the black box. Grinning, laughing, facepalming, crying, sometimes all at once, after looking at the abomination these data engineers or BI tools or our new LLM overlords generate.

If you think I sit in a corner full day doing some amazing performance work. Well, yes, at times I do that. But that's still less. Majority of the time is spent finding stupid patterns in a customer's 10000 query dump and making them go fast so that they can shower cash on us 💸. A lot of these companies use BI tools to generate these queries. BI tool on their own: uggghh...horrible query generation. LLMs on their own: actually pretty good query generation. BI tools with LLMs? Net negative to LLMs capibilites. Most of the time BI bloat LLMs with unnecessary context and rules which makes the model worse. And then they generate some really grotesque patterns.

I want to write about some of these patterns I come across in my daily life. Think of it as a [DailyWTF](https://thedailywtf.com/) equivalent to SQL queries published on my mood schedule `:P`.

Let's get started with today's entry. Not pasting the query directly, I have anonymized the table, columns and schema names. I have also simplified the query A LOT. Like reduced it from few thousand lines to 37.

```sql
WITH entity_segments AS (
  SELECT
    entity_name,
    segment_name,
    collect_list(DISTINCT entity_id) AS entity_ids
  FROM catalog.schema.entity_table
  WHERE entity_key = 'amg00235'
    AND component = 'Delivery'
    AND entity_type = 'linear'
  GROUP BY entity_name, segment_name
), entities AS (
  SELECT
    entity_name,
    map_from_entries(
      collect_list(struct(segment_name, entity_ids))
    ) AS segment_map
  FROM entity_segments
  GROUP BY entity_name
), collapsed AS (
  SELECT map_from_entries(
    collect_list(struct(entity_name, segment_map))
  ) AS entity_map
  FROM entities
)
SELECT to_json(
  named_struct(
    'result',
    map_from_arrays(
      array_sort(map_keys(entity_map)),
      transform(
        array_sort(map_keys(entity_map)),
        name -> entity_map[name]
      )
    )
  )
) AS result
FROM collapsed;
```

Concentrate on this part:
```sql
map_from_arrays(
    array_sort(map_keys(entity_map)),
    transform(
        array_sort(map_keys(entity_map)),
        name -> entity_map[name]
    )
)
```

Slightly more simplified:
Think of `expr0` as `array_sort(map_keys(entity_map))` and hence:

```sql
map_from_arrays(
    expr0,
    transform(
        expr0,
        name -> entity_map[name]
    )
)
```

Let's break it down.

- `map_from_arrays` takes two arrays: keys array and values array. It interleaves both of them to make a map.
For e.g. for `map_from_arrays(['1', '2'], ['a', 'b'])`, function will output a map: `[{'1': 'a'}, {'2': 'b'}]`.
- `map_keys` takes input of a map and gives an array of its keys.
- `transform` takes in an array and applies user defined operations on it and outputs another array. [`map`](https://doc.rust-lang.org/stable/std/iter/struct.Map.html) function equivalent of SQL.

In the query above, our top level function is `map_from_arrays` function. Its `keys` array argument is an array of keys of map: `entity_map`. These are fed into a sorted before passing them onto for map conversion. On the other side, `values` array argument is output of `transform` function. `transform` function is just getting corresponding values of the keys of `entity_map` in sorted order. Basically, we are extracting keys and values of map `entity_map` and feeding it to `map_from_arrays` to re-make the map again 🤦.

I am guessing author wanted to sort the map keys and get values of it in a particular order and hence the usage of `array_sort`. But the point is `map_from_arrays` does not guarantee order of the keys in the final map and hence all of this dance was useless 🙃.

`Much Ado About Nothing` [ref](https://en.wikipedia.org/wiki/Much_Ado_About_Nothing).

This is not even near the worst offending query I have come across. It is one of the most tamed ones. There are horrors out there in the world. And I am finally ready to expose some of them to my readers. Look forward to more of these silly rants `xD`.
