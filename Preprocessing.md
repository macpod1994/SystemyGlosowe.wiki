# Detection of isolated words from limited dictionary
Signal after acquisition should go in order through following modules:
  
1. Preprocessing module
2. Feature extraction algorithm
3. Module evaluating similarity with patterns from dictionary
4. Classification

# Preprocessing
Preprocessing should be composed of:

1. Low-pass filtering
2. Discretization
3. Quantization
4. Normalization which is understood as removal of mean value and scaling
5. Noise removal
6. Preemphasis - reinforcement of higher frequencies, which are dependent on consonants and are usually to weak to detect.
7. Speaker activity detection - usually implemented by monitoring signal energy
8. Signal division into frames. Frames should overlap by 25-50% and their width should be about 10-20ms.
9. DFT for each frame with application of windowing fuctions (i.e. Hanning, Hamming(most popular))
 
# Reference
Wykład z systemów głosowych 3.11.2016