CBA provides journal entries for CBA key assignments, [Author and Credits system](Author-and-Credits-system), and more.

### Remove Diary Entries

_Since CBA_A3 v3.13.0_, the CBA Help diary subject or the individual diary records can be deleted using:
```sqf
// init.sqf
0 spawn {
    waitUntil {!isNil "cba_help_DiaryRecordAddons"};

    // delete whole subject
    player removeDiarySubject "cba_help_docs";

    // or delete individual records
    player removeDiaryRecord ["cba_help_docs", cba_help_DiaryRecordKeys];
    player removeDiaryRecord ["cba_help_docs", cba_help_DiaryRecordCredits];
    player removeDiaryRecord ["cba_help_docs", cba_help_DiaryRecordAddons];
};
```