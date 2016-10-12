works for data frame, not data.table

# final.data %>% mutate_each_(funs(as.character), l1)

# final.data[,l1] <- lapply(final.data[,l1], as.character)

works for data.table
final.data[, (l1) := lapply(.SD, factor), .SDcols=l1] 