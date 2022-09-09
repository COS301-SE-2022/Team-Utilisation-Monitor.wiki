# Employee Utilisation Model

**Utilisation has 4 states**
- Under-utilized (<0.5)
- Fairly-utilized (>=0.5 && <0.75)
- heavily-utilized (>=0.75 && < 1)
- fully-utilized(=1)
- Over-utilized (>1)

Scenario:
- project: KingFisher
- Team: TaskForce 141
- Manhours: 50 hours
- Max_work_week=37.5 hours per week. This value is set by the admin and dictates how many hours per week every employee should work.
- Team members: Soap, Price, Roach, Yuri, Gaz **(num_employees=5)**

### Methodology

The project is 50 hours long. Thus the number of hours that each employee should work is calculated as **Manhours/num_employees**</br>

* 50/5=10 hours per employee per week.

Utilisation for a single employee will be: **hours_per_employee/max_work_week**

* 10/37.5 *100 =27% utilised. Thus, the employee is **under-utilised** and should be given more work. 

# Team-utilisation Model

Scenario:

- Team: Task force 141
- projects: prisoner627 (50), Chernobyl (20), manhunter(10), overlord (34)

### Methodology

![utilisation_model drawio (1)](https://user-images.githubusercontent.com/78546122/179876598-1aa52fb7-7951-4f6c-b3b3-bc203db03d6b.png)

we've got 4 project in this team (141). In total each member is expected to work:

- (50/5)+(20/5)+(10/5)+(34/5)=10+4+2+6.8=22.8 hours **remember that the work is divided among the worker. Each worker should not exceed 37.5 hours**

In total, the team is working:

- **22.8 * 5= 114 hours (141)**

- utilisation = total working hours of members/ total hours of the team's projects
- Utilisation = **114/(50+20+10) * 100=100 % utilised. Thus, fully-utilised.** 

- **Remember that, the members are part of other projects as well, while their utilisation<=37.5. So it's not going to be a perfect 100.**
- **This is a perfect 100 because they are all members of the same team**

# Utilsation Model: Many Projects, Many Teams

![utilisation_model_many drawio (1)](https://user-images.githubusercontent.com/78546122/189437641-3cbca9e3-8de7-44ff-96cb-3e4eb38464ba.png)


# Deployment Model

![deployment_model drawio (1)](https://user-images.githubusercontent.com/78546122/188276762-6f1c369f-d6f1-4982-8663-ea2340d74537.png)























