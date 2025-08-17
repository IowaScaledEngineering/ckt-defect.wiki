Each defect message has an associated probability.  This is a proposal for how to implement and use those probabilities.

# Probability Assignment
Each defect message gets a probability number assigned to it from 0 to 9999.  This roughly means that N out of every 10,000 axles, that particular message will get triggered.  It is roughly (not exactly) because of the possible interaction with other defect messages (see below).  A value of zero means that message will never get triggered.  A value of 9999 means it is (almost) always triggered.

_Note: A max value of 9999 is used here because it limits the number of digits needed to be displayed on the screen and should be sufficiently close to "occurs every time" for any realistic use cases._

# Implementation
At each axle detected, there is a "roll of the dice" to determine if that axle triggers a defect.  For a case of only one defect message, this is pretty simple.  Pick a random number from 1 to 10,000.  If the assigned defect probability value above is greater than or equal to the random number, then a defect occurred.

In the case of multiple defect messages, each with independent probabilities, do the same "roll of the dice" as above, but start with the message with the lowest probability number.  If that one "wins" and triggers a defect, you're done.  If not, then go to the next message with the next higher probability, and so on.  By starting with the lowest probability messages and working up, it prevents the high probability message from stomping on the lower ones, making their effect occurrence rate even lower than set.

For a case where all defect messages have equal - and high - probability, the built-in sorting bias of the sorting algorithm may influence the effective probabilities, but this seems like an unlikely case.

