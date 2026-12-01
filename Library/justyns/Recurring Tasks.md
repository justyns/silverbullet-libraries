---
name: Library/justyns/Recurring Tasks
tags: meta/library
author: justyns
---
# Recurring Tasks

Stamps a completion date on tasks when you mark them as done, and adds the next occurrence of recurring tasks above the completed one. Reads SilverBullet attributes or the [Obsidian Tasks](https://publish.obsidian.md/tasks/) emoji format:

```
* [ ] Clean the coffee machine [deadline: 2026-10-17] [recurring: +21 days]
* [ ] Pay the electric bill [due: 2026-10-17] [recurring: every month]
* [ ] Change the furnace filter 📅 2026-10-05 🔁 every 90 days when done
```

* Attribute tasks get `[completed: YYYY-MM-DD]`. Emoji tasks get `✅ YYYY-MM-DD`.
* The date comes from `[due: …]`, `[deadline: …]` or `📅`, and the rule from `[recurring: …]` or `🔁`.
* Rules, where the unit is `day`, `week`, `month` or `year` (plural or not, or `d`, `w`, `m`, `y` after `+`):

  | Rule | Next date | Example |
  |---|---|---|
  | `every week`, `every 3 days`, `+2w` | The task's date plus the step, even when you finish late | `every month` from 2026-01-31 gives 2026-02-28 |
  | `++1w`, `++2 months` | The task's date plus whole steps, to the first date after today | `++1w` from a missed Monday gives next Monday |
  | `every 3 days when done`, `after 2 weeks`, `.+1m` | The day you check it off plus the step | checked off 2026-10-13 with `.+1w` gives 2026-10-20 |
  | `every thursday`, `every mon, wed and fri`, `every weekday`, `every weekend` | The next of those days after the task's date | `every mon and thu` from Monday gives Thursday |
  | `every other thursday`, `every other tue and thu` | The same, in every second week from the task's week | `every other thursday` from a Thursday gives the Thursday two weeks later |
  | `every month on the 15th`, `every month on the last day`, `every 3 months on the 1st` | That day of the month, clamped to the month's last day | `every month on the 31st` from Jan 31 gives Feb 28 |
  | `every month on the 3rd tuesday`, `every month on the last monday` | That weekday of the month. Months without a 5th one are skipped | `every month on the 2nd friday` from Oct 9 gives Nov 13 |

  Weekday rules take `when done` too, counting from the day you check the task off. Day names can be full or short (`thu`, `thurs`).

* `/daily`, `/weekly`, `/monthly` and `/yearly` set the current line's rule, turning it into a task if needed and adding its first date as the deadline if it has no date. `/repeat` asks for any rule.
* Checking a task from a query result or widget does not stamp or repeat it.
* Another library can set `recurringTasks.ignore(taskText)` to return true for tasks this one should leave alone.
* [[Library/justyns/Task Emoji Attributes]] makes emoji tasks queryable as attributes.

## Implementation

```space-lua
recurringTasks = recurringTasks or {}

local datePattern = "%d%d%d%d%-%d%d%-%d%d"

local function parseDate(date)
  local y, m, d = date:match("^(%d%d%d%d)-(%d%d)-(%d%d)$")
  return tonumber(y), tonumber(m), tonumber(d)
end

local function daysInMonth(y, m)
  return os.date("*t", os.time({year = m == 12 and y + 1 or y, month = m % 12 + 1, day = 1, hour = 12}) - 86400).day
end

local function addMonths(date, n)
  local y, m, d = parseDate(date)
  local months = y * 12 + (m - 1) + n
  y, m = months // 12, months % 12 + 1
  return string.format("%04d-%02d-%02d", y, m, math.min(d, daysInMonth(y, m)))
end

local function noon(date)
  local y, m, d = parseDate(date)
  return os.time({year = y, month = m, day = d, hour = 12})
end

local function addDays(date, n)
  return os.date("%Y-%m-%d", noon(date) + n * 86400)
end

-- Rounded because a DST change shifts noon by an hour.
local function daysBetween(a, b)
  return math.floor((noon(b) - noon(a)) / 86400 + 0.5)
end

local function monthsBetween(a, b)
  local ay, am = parseDate(a)
  local by, bm = parseDate(b)
  return (by - ay) * 12 + bm - am
end

-- Each pattern captures a count and a unit. "date" counts from the task's date, "done" from the
-- completion day, and "future" from the task's date in whole steps until it is after the completion day.
local rulePatterns = {
  {"^every%s*(%d*)%s*(%a+)$", "date"},
  {"^%+(%d+)%s*(%a+)$", "date"},
  {"^%+%+(%d+)%s*(%a+)$", "future"},
  {"^every%s*(%d*)%s*(%a+)%s+when%s+done$", "done"},
  {"^after%s*(%d*)%s*(%a+)$", "done"},
  {"^%.%+(%d+)%s*(%a+)$", "done"},
}

-- Each unit as a number of days or months.
local units = {day = {"day", 1}, week = {"day", 7}, month = {"month", 1}, year = {"month", 12}}

-- Patterns that match a due date up to the date itself, and the text to write in front of the new date.
local dueFormats = {
  {"%[due:%s*", "[due: "},
  {"%[deadline:%s*", "[deadline: "},
  {"📅%s*", "📅 "},
}

local unitNames = {d = "day", w = "week", m = "month", y = "year"}

-- os.date's wday numbering, Sunday = 1.
local weekdayNames = {
  sunday = 1, sun = 1, monday = 2, mon = 2, tuesday = 3, tue = 3, tues = 3, wednesday = 4, wed = 4,
  thursday = 5, thu = 5, thur = 5, thurs = 5, friday = 6, fri = 6, saturday = 7, sat = 7,
}
local weekdayGroups = {weekday = {2, 3, 4, 5, 6}, weekend = {1, 7}}

-- "every thursday", "every mon, wed and fri", "every other tuesday", "every weekday", each optionally
-- followed by "when done". Returns the weekday set and the step in weeks, or nil.
local function parseWeekdays(rule)
  local done = rule:find("%s+when%s+done$") ~= nil
  local body = rule:gsub("%s+when%s+done$", "")
  local other, list = body:match("^every%s+(other%s+)(.+)$")
  if not other then
    list = body:match("^every%s+(.+)$")
  end
  if not list then
    return nil
  end
  local days, any = {}, false
  for word in (list:gsub(",", " ")):gmatch("%S+") do
    if word ~= "and" then
      word = (weekdayNames[word] or weekdayGroups[word]) and word or word:gsub("s$", "")
      local group = weekdayGroups[word]
      if group then
        for _, d in ipairs(group) do
          days[d] = true
        end
      elseif weekdayNames[word] then
        days[weekdayNames[word]] = true
      else
        return nil
      end
      any = true
    end
  end
  if not any then
    return nil
  end
  return {unit = "weekday", weekdays = days, count = other and 2 or 1, from = done and "done" or "date"}
end

local function weekday(date)
  return os.date("*t", noon(date)).wday
end

local ordinals = {first = 1, ["1st"] = 1, second = 2, ["2nd"] = 2, third = 3, ["3rd"] = 3, fourth = 4, ["4th"] = 4,
  fifth = 5, ["5th"] = 5, last = -1}

-- "every month on the 15th", "every 2 months on the last day", "every month on the 3rd tuesday" or
-- "on the last monday". Returns the month step and either day (a number or "last") or nth and wday.
local function parseMonthPattern(rule)
  local count, spec = rule:match("^every%s*(%d*)%s*months?%s+on%s+(.+)$")
  if not spec then
    return nil
  end
  spec = spec:gsub("^the%s+", "")
  local r = {unit = "monthpattern", count = tonumber(count) or 1, from = "date"}
  local d = tonumber(spec:match("^(%d%d?)$") or spec:match("^(%d%d?)[snrt][tdh]$"))
  if d and d >= 1 and d <= 31 then
    r.day = d
  elseif spec == "last day" then
    r.day = "last"
  else
    local nth, dayName = spec:match("^(%S+)%s+(%a+)$")
    if not (nth and ordinals[nth] and weekdayNames[dayName]) then
      return nil
    end
    r.nth, r.wday = ordinals[nth], weekdayNames[dayName]
  end
  return r.count > 0 and r or nil
end

-- The date a month pattern falls on in year y, month m, or nil when that month has no such day (a 5th Friday).
local function monthPatternDate(y, m, r)
  local dim = daysInMonth(y, m)
  local d
  if r.day then
    d = r.day == "last" and dim or math.min(r.day, dim)
  else
    local first = 1 + (r.wday - weekday(string.format("%04d-%02d-01", y, m))) % 7
    d = r.nth == -1 and first + 7 * ((dim - first) // 7) or first + 7 * (r.nth - 1)
    if d > dim then
      return nil
    end
  end
  return string.format("%04d-%02d-%02d", y, m, d)
end

-- The first day after date that the pattern falls on, in months a multiple of the step from date's month.
local function nextMonthPattern(date, r)
  local y, m = parseDate(date)
  for k = 0, 60 do
    local months = y * 12 + (m - 1) + k * r.count
    local candidate = monthPatternDate(months // 12, months % 12 + 1, r)
    if candidate and candidate > date then
      return candidate
    end
  end
end

-- The first day after base on one of the weekdays, in weeks that are a multiple of count weeks from base's week.
local function nextWeekday(base, r)
  local baseMonday = addDays(base, -((weekday(base) + 5) % 7))
  for i = 1, 7 * r.count + 7 do
    local d = addDays(base, i)
    local monday = addDays(d, -((weekday(d) + 5) % 7))
    if r.weekdays[weekday(d)] and (daysBetween(baseMonday, monday) // 7) % r.count == 0 then
      return d
    end
  end
end

-- A rule such as "every 2 weeks when done" as {count = 2, unit = "week", from = "done"}, where unit is
-- day, week, month or year and from is "date", "done" or "future" (see rulePatterns). Weekday rules
-- have unit "weekday", weekdays (a set of os.date wday numbers) and count in weeks. nil if not understood.
function recurringTasks.parseRule(rule)
  rule = string.trim(rule:lower())
  local pattern = parseWeekdays(rule) or parseMonthPattern(rule)
  if pattern then
    return pattern
  end
  for _, p in ipairs(rulePatterns) do
    local count, word = rule:match(p[1])
    if word then
      word = word:gsub("s$", "")
      local unit = unitNames[word] or word
      count = tonumber(count) or 1
      if units[unit] and count > 0 then
        return {count = count, unit = unit, from = p[2]}
      end
      return nil
    end
  end
end

-- The first date on or after today for a rule: today for a fixed step, or the pattern's next day for
-- weekday and day-of-month rules.
function recurringTasks.firstDate(rule)
  local r = recurringTasks.parseRule(rule)
  local today = os.date("%Y-%m-%d")
  if r and (r.unit == "weekday" or r.unit == "monthpattern") then
    return recurringTasks.nextDate(addDays(today, -1), rule, today)
  end
  return today
end

-- The next date for a rule such as "every month", "+21 days" or "every 30 days when done", or nil if the rule is not understood.
function recurringTasks.nextDate(due, rule, today)
  local r = recurringTasks.parseRule(rule)
  if not r then
    return nil
  end
  if r.unit == "weekday" then
    return nextWeekday(r.from == "done" and today or due, r)
  elseif r.unit == "monthpattern" then
    return nextMonthPattern(due, r)
  end
  local size = r.count * units[r.unit][2]
  local add, between = addDays, daysBetween
  if units[r.unit][1] == "month" then
    add, between = addMonths, monthsBetween
  end
  if r.from == "done" then
    return add(today, size)
  end
  local steps = 1
  if r.from == "future" then
    -- One multiplied step from due. Adding a month at a time would pin a Jan 31 task to the 28th after February.
    steps = math.max(1, between(due, today) // size)
    if add(due, size * steps) <= today then
      steps = steps + 1
    end
  end
  return add(due, size * steps)
end

-- For a task's text (from its checkbox on) just after it was checked, returns the
-- stamped text and, for a recurring task, the text of its next occurrence (or nil).
function recurringTasks.complete(taskText, today)
  local usesEmoji = taskText:find("📅") or taskText:find("🔁")
  local stamped = string.trimEnd(taskText) .. (usesEmoji and " ✅ " .. today or " [completed: " .. today .. "]")
  local rule = taskText:match("%[recurring:%s*([^%]]+)%]") or taskText:match("🔁%s*([%w%.%+ ]+)")
  if not rule then
    return stamped
  end
  for _, f in ipairs(dueFormats) do
    local due = taskText:match(f[1] .. "(" .. datePattern .. ")")
    if due then
      local nextDue = recurringTasks.nextDate(due, rule, today)
      if not nextDue then
        error("Unknown recurrence rule: " .. rule)
      end
      local nextText = taskText:gsub("^%[.%]", "[ ]", 1)
      nextText = nextText:gsub(f[1] .. datePattern, f[2] .. nextDue, 1)
      return stamped, nextText
    end
  end
  return stamped
end

function recurringTasks.uncomplete(taskText)
  local text = taskText:gsub("%s*✅%s*" .. datePattern, "")
  return (text:gsub("%s*%[completed:%s*" .. datePattern .. "%]", ""))
end

event.listen {
  name = "task:stateChange",
  run = function(e)
    local d = e.data
    if not d.text then
      return
    end
    local text = editor.getText()
    local taskText = text:sub(d.from + 1, d.to)
    if recurringTasks.ignore and recurringTasks.ignore(taskText) then
      return
    end
    if d.newState == "x" or d.newState == "X" then
      local stamped, nextText = recurringTasks.complete(taskText, os.date("%Y-%m-%d"))
      local changes = {{from = d.from, to = d.to, insert = stamped}}
      if nextText then
        local lineStart = d.from
        while lineStart > 0 and text:sub(lineStart, lineStart) ~= "\n" do
          lineStart = lineStart - 1
        end
        local prefix = text:sub(lineStart + 1, d.from)
        table.insert(changes, 1, {from = lineStart, insert = prefix .. nextText .. "\n"})
      end
      editor.dispatch({changes = changes})
    elseif d.newState == " " then
      editor.dispatch({changes = {from = d.from, to = d.to, insert = recurringTasks.uncomplete(taskText)}})
    end
  end
}

-- Sets the current line's rule, replacing any existing one. A line without a checkbox becomes a task,
-- and one without a date gets today as its deadline.
local function setRule(rule)
  if not recurringTasks.parseRule(rule) then
    error("Unknown repeat rule: " .. rule)
  end
  local line = editor.getCurrentLine()
  local text = line.textWithCursor
  if not text:find("^%s*[%*%-] %[[^%]]*%]") then
    text = "* [ ] " .. text:gsub("^%s*[%*%-]%s*", "")
  end
  text = text:gsub("%s*%[recurring:%s*[^%]]*%]", "")
  text = text:gsub("%s*🔁%s*[%w%.%+ ]+", "")
  text = string.trimEnd(text)
  if text:find("📅") then
    text = text .. " 🔁 " .. rule
  else
    if not (text:find("%[deadline:") or text:find("%[due:")) then
      text = text .. " [deadline: " .. recurringTasks.firstDate(rule) .. "]"
    end
    text = text .. " [recurring: " .. rule .. "]"
  end
  editor.replaceRange(line.from, line.to, text, true)
end

for name, rule in pairs({daily = "every day", weekly = "every week", monthly = "every month", yearly = "every year"}) do
  slashCommand.define {
    name = name,
    run = function()
      setRule(rule)
    end
  }
end

slashCommand.define {
  name = "repeat",
  run = function()
    local rule = editor.prompt("Repeat rule (every week, ++1m, every 3 days when done, …)", "every week")
    if rule and string.trim(rule) ~= "" then
      setRule(string.trim(rule))
    end
  end
}
```
