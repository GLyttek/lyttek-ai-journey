# Can I tell which five videos were copied?

In my synthetic test, the 09:00 UTC list included video `E`. Two minutes later a new upload, `F`, had pushed it out of the latest five. I could replace E with F and hand you a byte-for-byte identical CSV file. The last line still read `Weekly update,20`.

The job sounds straightforward: take the five most recent public videos on one YouTube channel and put their titles and view counts in a Google Doc. If I only want a quick list to read over coffee, those two columns will do. If I intend to come back next week and work out how many views each video gained, I need to know which *Weekly update* I'm looking at.

## What a refresh would change

I ran this comparison offline in Python with two synthetic lists. There was no desktop agent, browser or live account. I wanted the five uploads and counts I’d seen at 09:00 UTC, in any row order.

| Video ID | Title at 09:00 | Views |
|---|---|---:|
| A | Setup | 120 |
| B | Import | 80 |
| C | Search | 60 |
| D | Backup | 40 |
| E | Weekly update | 20 |

I gave `E` and `F` the same title and view count and left the other four videos alone. That let me isolate what I lost by dropping the video ID.

The first check sorts the title/count pairs and compares the resulting CSV bytes. The other two compare complete rows, including the IDs, with each source list. Sorting whole rows preserves duplicates and lets me move a row without detaching its count.

| Report | Rows | Total views | Same CSV as 09:00? | Full rows vs. 09:00 | Full rows vs. 09:02 |
|---|---:|---:|:---:|:---:|:---:|
| Original | 5 | 320 | True | match | differ |
| Reversed | 5 | 320 | True | match | differ |
| New upload | 5 | 320 | True | differ | match |
| Swapped | 5 | 320 | False | differ | differ |

In the last row, *Setup* got the 80 views that belonged to *Import*, and *Import* got 120. Checking the IDs and the total would let that mistake through. Comparing title/count pairs catches the swap, but it misses the substitution of `F` for `E`. By the time the CSV writer gets the data, the only field that changed is gone.

What worries me more is the first row. If I refresh the channel at 09:02 and use it as my answer key, I'll reject a correct report and accept the one with the new upload. Even with the original five IDs, a single extra view on `B` is enough to make the earlier copy differ. Without a record of the first observation, I can't tell whether the agent copied it correctly.

<details>
<summary>Reproduce the comparison with Python 3 (tested with 3.13.5)</summary>

```python
from csv import writer
from io import StringIO

early = [("A", "Setup", 120), ("B", "Import", 80),
         ("C", "Search", 60), ("D", "Backup", 40),
         ("E", "Weekly update", 20)]
late = early[:-1] + [("F", "Weekly update", 20)]
swapped = [("A", "Setup", 80), ("B", "Import", 120)] + early[2:]

def visible(rows):
    out = StringIO(newline="")
    writer(out).writerows(sorted((title, views) for _, title, views in rows))
    return out.getvalue().encode("utf-8")

def compare(report, reference):
    if reference is None or report is None:
        return "unknown"
    return "match" if sorted(report) == sorted(reference) else "differ"

for name, rows in [("Original", early), ("Reversed", early[::-1]),
                   ("New upload", late), ("Swapped", swapped)]:
    print(name, len(rows), sum(v for _, _, v in rows),
          visible(rows) == visible(early),
          compare(rows, early), compare(rows, late), sep=" | ")

one_more = [(key, title, v + (key == "B")) for key, title, v in early]
print(compare(early, one_more), compare(early, None))
```

The final line prints `differ unknown`: first with one extra view on `B`, then with the original reference missing. The example assumes complete, well-formed rows whenever a list is present. It tests the comparison, not how the five videos were selected.

</details>

## What I’d put in the document

OpenAI reports shorter task times for Skydive on OSWorld 2.1.[1] For this report I’d stop the clock when I could use the numbers. If I have to reopen five videos, that time counts too. By then I may be checking a different list.

I'd keep the two columns and make each title a link to the video. The YouTube Data API gives me a unique video `id` alongside `snippet.title` and `statistics.viewCount`.[2]
A separate collector could save those fields with the channel, selection rule and observation time. For a collection spread over several requests, each count needs its own timestamp.

For a recurring report the collector could generate the table directly. If a desktop agent edits the document, I can compare its work with the same record. But if the collector skipped a video, a perfect copy will skip it too. To check selection I need the channel listing as it appeared then, including the first video left out.

## Checking a particular tab

Suppose last week’s report is on the first tab of a shared Google Doc and the agent should update the second. Here’s how I’d check the handoff through the API. The offline test didn’t touch a live document.

If I control the writer, I'd target the approved document and tab explicitly and send `documents.batchUpdate` with `writeControl.requiredRevisionId`. Google rejects the request if that revision is no longer current.[3]
That gives me a chance to inspect a colleague's edit before retrying. I can't assume an agent typing into the editor has applied that condition.

For the read-back, `documents.get` retrieves the latest version of the specified document.[4]
With `includeTabsContent=false` and no field mask requesting tabs, the top-level content fields describe the first tab.[4]
With `includeTabsContent=true` I can find the approved tab by its ID in `tabProperties` and read its `documentTab.body`.[4][5]

I'd extract the video ID from each title link and compare the complete rows against the saved observation. A missing link leaves me with a narrower result: I can confirm that the text says `Weekly update,20`, but I can't say which upload it refers to. Even a full match tells me what's there when I look, not who put it there.

If the brief changes to “give me the latest five now,” I'd date the new report and keep the 09:00 copy. Next week I'll need the link to `E` and its starting count of 20. Asking for the latest five again would have lost me that video after just two minutes.

## Sources

[1] https://openai.com/index/meet-skydive — OpenAI, Meet Skydive (14 December 2026)

[2] https://developers.google.com/youtube/data/reference/rest/v3/videos — YouTube Data API, Videos

[3] https://developers.google.com/workspace/docs/api/reference/rest/v1/documents/batchUpdate — Google Docs API, documents.batchUpdate

[4] https://developers.google.com/workspace/docs/api/reference/rest/v1/documents/get — Google Docs API, documents.get

[5] https://developers.google.com/workspace/docs/api/how-tos/tabs — Google Docs API, Work with tabs
