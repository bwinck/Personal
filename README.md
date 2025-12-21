# Personal
This was a client-facing project that I took part in where I was tasked with working with an
attorney on an employment class action lawsuit. For this project, my role as a data scientist
was to analyze an excel spreadsheet dataset that contained information regarding a companies
payroll information for select employees. Some of the data that could be found in this dataset
consisted of employees names, clock in time, clock out time, lunch-break time, work date, and
other pay roll based information. This lawsuit was brought to us due to employees not getting
enough lunch period time and were working more than they legally should have been due to
their insuﬃcient lunch period time. The attorney I was working with provided me with the
dataset, context on the problem, and employment rules for the state in which the company
was based in. The rules she provided me with outlined how much time each employee should
be entitled to for their lunch break depending on how long their current shift has lasted. Using
the rules and the dataset that she provided, I created the notebook above that flagged each
instance where an employee was not given enough lunch period time and was forced to work. I
then created rule-specific columns that depicted what state employment rule(s) were broken so
that the attorney could easily tell what the company did wrong for that employee. I also was
tasked with comparing the excel payroll dataset with each employees pay statements to
ensure that the companies dataset and employees pay statements aligned in terms of regular
working, holiday, and overtime hours.
Here are the employment rules that I had to follow:
An employer may not employ an employee for a work period of more than five hours per day
without providing the employee with a meal period of not less than thirty minutes (except that if
the total work period per day of the employee is no more than six hours, the meal period may
be waived by mutual consent of both the employer and employee). An employer may not
employ an employee for a work period of more than 10 hours in a workday without providing a
second meal period. This second meal period may be waived if the total hours of work are no
more than 12 hours and the first meal period has not been waived.
When an employee works for a work period of more than five hours, a meal period must be
provided no later than the end of the employee’s fifth hour of work (in other words, no later
than the start of the employee’s sixth hour of work). If the employee’s meal period starts before
the end of the employee’s fifth hour of work but ends after the start of the employee’s sixth
hour, or no part of the meal period begins before the start of the sixth hour of work, this will be
considered a late meal period.
When an employee works for a period of more than 10 hours, a second meal period must be
provided no later than the end of the employee’s tenth hour of work (in other words, no later
than the start of the employee’s eleventh hour of work). If the employee’s second meal period
starts before the end of the employee’s tenth hour of work but ends after the start of the
employee’s eleventh hour, or no part of the second meal period begins before the start of the
eleventh hour of work, this will be considered a late meal period.
