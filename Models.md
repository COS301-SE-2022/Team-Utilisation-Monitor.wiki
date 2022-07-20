# Employee Utilisation Model

**Utilisation has 4 states**
- Under-utilized (<0.5)
- Fairly-utilized (>=0.5 && <0.75)
- heavily-itilzed (>=0.75 && < 1)
- Over-utilzed (>=1)

Scenario:
- project: KingFisher
- Team: TaskForce 141
- Manhours: 50 hours
- Max_work_week=37.5 hours per week. This value is set by the admin and dictates how many hours per week every employee should work.
- Team members: Soap, Price, Roach, Yuri, Gaz **(num_employees=5)**

### Methodology

The project is 50 hours long. Thus the number of hours that each employee should work is calculated as **Manhours/num_employees**</br>

* 50/5=10 hours per employee

Utilisation for a single employee will be: **hours_per_employee/max_work_week**

* 10/37.5 *100 =27% utilised. Thus, the employee is **under-utilised** and should be given more work. 

# Team-utilisation Model

Scenario:

- Team: Task force 141
- projects: prisoner627 (50), Chernobyl (20), manhunter(10), overlord (34)
- team_metric: 150 hours. A team shouldn't be expected to work more than 150 hours i.e **37.5 hours per week * 4 months=150 hours**

**team_metric is just a number. And can be adjusted based on the company. Like the 37.5 hours, it's there to benchmark the teams**

### Methodology

![utilisation_model drawio](https://user-images.githubusercontent.com/78546122/179870626-08eb486d-c629-4f62-b2e8-b8db47b2bac7.png)

we've got 4 project in this team (141). In total each member is expected to work:

- (50/5)+(20/5)+(10/5)+(34/5)=10+4+2+6.8=22.8 hours **remember that the work is divided among the worker. Each worker should not exceed 37.5 hours**

In total, the team is working:

- **22.8 * 5= 114 hours (141)**

Utilisation = **114/150*100=76 % utilised. Thus, heavily-utilised.** We can add more projects to the team to give them more load.  




















