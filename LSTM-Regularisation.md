# Motivation 

Based on the analysis comparing test and training performances between a classical feed-forward neural network and an LSTM, it became clear that we should use more aggressive regularisation techniques in order to avoid overfitting. Here we compare several dropout regularisation approaches: no additional dropout (beside the one we already have at the last layer) "LSTM00", dropout (with probability 0.5) on input gates "LSTM10" , dropout (with probability 0.5) on recurrent connections "LSTM01", and both "LSTM11". 

# Plot - test set



# Plot - training set 



# Observation 

We see that even after 40 epochs, the regularised models still have the potential to improve on the test set, whereas "LSTM00" clearly goes down before 40 epochs.   