---
type: daily
---
- <% tp.file.cursor() %>

---
> [!todo]+  Due Today
> ```tasks
(due in <% moment(tp.file.title, "YYYY-MM-DD").format("YYYY-MM-DD")%>) AND (not done)
sort by priority
hide due date
hide task count
show tree```

> [!warning]+ Past Due
> ```tasks
(due before <% moment(tp.file.title, "YYYY-MM-DD").format("YYYY-MM-DD")%>) AND (not done)
sort by due
hide task count
show tree```

> [!info]+ Incoming 7 days
> ```tasks
(due in <% moment(tp.file.title, "YYYY-MM-DD").add(1, "day").format("YYYY-MM-DD")%> <% moment(tp.file.title, "YYYY-MM-DD").add(7, "day").format("YYYY-MM-DD")%>) AND (not done)
sort by due
hide task count
show tree```

> [!success]+ Completed Today
> ```tasks
(done <% moment(tp.file.title, "YYYY-MM-DD").format("YYYY-MM-DD")%>)
sort by done reverse
hide due date
hide task count```