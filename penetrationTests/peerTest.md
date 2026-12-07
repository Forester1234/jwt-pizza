Justin Forester Chapman and Steven Brown

## Self attacks
### J. Forester Chapman:
| Item | Result |
| :---: | :---: |
| Date | December 6, 2026 |
| Target | https://pizza.foresterspizzawebsite.click/ |
| Classification | Broken Access Control |
| Severity | 2 |
| Description | Modified Delete request from a diner account deleted a diners account |
| Images | <img width="809" height="633" alt="Screenshot 2026-12-06 at 8 52 03 PM" src="https://github.com/user-attachments/assets/40016597-1a44-4373-b0b3-48fe48043585" /> There used to be a diner named Phillip, the Admin account was not used to remove him |
| Corrections | Require administrator authorization for Delete-user endpoint |

| Item | Result |
| :---: | :---: |
| Date | December 6, 2026 |
| Target | https://pizza.foresterspizzawebsite.click/ |
| Classification | Broken Access Control |
| Severity | 2 |
| Description | Modified Delete request from a diner account deleted a franchise |
| Images | <img width="809" height="235" alt="Screenshot 2026-12-06 at 9 44 45 PM" src="https://github.com/user-attachments/assets/5f898e18-3570-4c11-b5f1-68e5492ade48" /> There used to be a franchise called DoomedFranchise, the Admin account was not used to delete it |
| Corrections | Require administrator authorization for Delete-franchise endpoint |

| Item | Result |
| :---: | :---: |
| Date | December 6, 2026 |
| Target | https://pizza.foresterspizzawebsite.click/ |
| Classification | Broken Access Control |
| Severity | 1 |
| Description | Modified Get request from a diner account acquired user info |
| Images | <img width="901" height="673" alt="Screenshot 2026-12-06 at 10 24 28 PM" src="https://github.com/user-attachments/assets/3a83ebad-105a-43ac-8617-efe746b3c0a5" /> Diner requested user-listing and received the names, emails, roles, and franchise id's of other users |
| Corrections | Require administrator authorization for user-listing endpoint |

| Item | Result |
| :---: | :---: |
| Date | December 7, 2026 |
| Target | https://pizza.foresterspizzawebsite.click/ |
| Classification | Mishandled Exceptions |
| Severity | 1 |
| Description | A ' in the Username of the updateUser function caused an error, which returned MySQL error details, internal file paths, function names, and stack traces |
| Images | <img width="701" height="550" alt="Screenshot 2026-12-07 at 9 54 25 AM" src="https://github.com/user-attachments/assets/24b138d4-4c14-493a-a61f-a73f29e5b756" /> Server information is sent to client |
| Corrections | Have the backend’s default error handler in service.js not return err.message and err.stack to the client, keep that only send that in server-side logs |

| Item | Result |
| :---: | :---: |
| Date | December 7, 2026 |
| Target | https://pizza.foresterspizzawebsite.click/ |
| Classification | Insecure Design |
| Severity | 3 |
| Description | The price value of the JSON order request can be modified |
| Images | <img width="701" height="550" alt="Screenshot 2026-12-07 at 11 37 08 AM" src="https://github.com/user-attachments/assets/33334f60-3217-4e21-8cee-3f10e6c6ac3d" /> jeff frank ordered 3 pizzas for free |
| Corrections | The backend should retrieve menu prices directly from the database and calculate order totals server-side. |
  
### Steven Brown:
| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

## Peer attacks
### J. Forester Chapman attacks on Steven Brown:
| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

### Steven Brown attacks on J. Forester Chapman:
| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

| Item | Result |
| :---: | :---: |
| Date |  |
| Target |  |
| Classification |  |
| Severity |  |
| Description |  |
| Images |  |
| Corrections |  |

## Combined summary of learnings

## Star Rating.
