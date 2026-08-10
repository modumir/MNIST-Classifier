- [x] ~~Change stats saving to JSON format or something more easily viewed.~~ 

**Changed to csv file for easy vewing.**

- [x] ~~Add saving the model weights.~~ 

**Need way of automating loading properly, but saving and loading are fully functional**

- [x] ~~Make function which shows image alongside prediction.~~
- [x] ~~Show which digit each model had the most issues with [mean and std of precision recall, and maybe F1 score and how far each digit deviates from that].~~ 

**Added this in a print, could potentially add more to the barplots to show mean as a dotted line and std as a shaded area around the line**

- [x] ~~Add mean and std to bar plots.~~

- [x] ~~Automate inputting new experiments [experiment_info, initialising the model, initialising the optimiser and loss criterion, etc].~~

- [x] ~~Add more models and test for optimal hyperparameters.~~

**Implemented grid search and shotgun searching from first principles. Decided there was no need for genetic as only one hyperparameter I could effectively optimise.**

- [x] ~~Save optimal models.~~


- [x] ~~Look at different plots for recall and precision.~~

** None found that were better for this specific scenario.**

- [x] ~~Add swarm plot for guesses for each digit (e.g. out of all the test images for 1, what did the model predict for each one?).~~

- [x] ~~Change shotgun to decrease temperature over time.~~

**Added anealing temperature so shotgun explores more at the beggning and slows down as it has seen more of the loss landscape resulting in higher probability of finding global maxima/minima.**

- [x] ~~Upload report.~~

- [ ] Refactor files in repo and add more metrics, such as F1 (stretch goal).

- [ ] Look into implementing type-II maximum likelihood (stretch goal).