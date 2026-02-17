---
tags: daily
created: 2025-11-16T13:07
updated: 17/11/2025 14:48
---

# <% moment(tp.file.title,'DD-dddd').format("dddd, MMMM DD, YYYY") %>

<< [[Dailies/<% tp.date.now("YYYY", -1) %>/<% tp.date.now("MM-MMMM", -1) %>/<% tp.date.now("DD-dddd", -1) %>|Yesterday]] | [[Dailies/<% tp.date.now("YYYY", 1) %>/<% tp.date.now("MM-MMMM", 1) %>/<% tp.date.now("DD-dddd", 1) %>|Tomorrow]] >>

---
## 🏁Daily Tasks
- [ ] 
- [ ] 
- [ ] 

---
## 🗒️Notes
- 

---
### Notes created today
```dataview
List FROM "" WHERE file.cday = date(<% tp.date.now("YYYY-MM-DD")%>) SORT file.ctime DESC
```
### Notes last touched today
```dataview
LIST FROM "" WHERE file.mday = date(<% tp.date.now("YYYY-MM-DD") %>) SORT file.mtime DESC
```