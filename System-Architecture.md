## Architecture

<img width="1018" alt="archtecture" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/4cab536e-db37-42dc-afe2-3c3edf2396c9">

---

***Server receives information & sends it to Web page***

`Receive`

> from Camera type 1
> 
- The ID value of the corresponding bus
- Information on the predicted location and location of the bus

> from Camera type 2
> 
- Congestion level and number of people waiting

`Send`

> to Web page
> 
- ID values and current locations for all buses
- Congestion level and number of people waiting at the main gate and AI station