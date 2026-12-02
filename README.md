# Number Theory: Addition

In this lab, you’ve learned about One Hot and Binary state machines and how to build them.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Names
Mika Calderon
Tim Palacios

## Summary
In this lab, we learned how to design and implement finite state machines. The two encoding 
methods we focused on were One Hot and Binary encoding. Using state tables, state diagrams, 
and KMaps, we were able to determine the next state logic and output equations for our 
five-state machine. We implemented our state machine using both encoding methods to see how 
they differ and tested both on our Basys3 board.

## Lab Questions

### Compare and contrast One Hot and Binary encodings
One Hot encoding uses one D-Flip-Flop for each state, so for this lab, we would need to use 
5 flip-flops. Only one flip-flop can be high (1) at a time, while all the other flip-flops 
are low (0). Binary encoding uses fewer flip-flops, 3 in this case, and assigns each state a 
unique binary value. Multiple bits need to be evaluated to determine the current state before 
calculating the next state, which can make the code more complicated.

### Which method did your team find easier, and why?
Our team found One Hot encoding to be easier, as each state having its own flip-flop made it 
easier to follow the state changes. The next-state equations were straightforward to code 
since we could easily see which states led into other states. Binary encoding does use less 
flip-flops, but it is not as simple to follow the logic because of it.

### In what conditions would you have to use one over the other? Think about resource utilization on the FPGA.
In conditions where there are more resources or simpl er code would be preferable, One Hot 
encoding would be the way to go. More flip-flops would be possible to use as the number of 
states increases, and the code could potentially be faster. If the amount of resources is 
limited, Binary encoding would be better over One Hot, as fewer flip-flops are needed.