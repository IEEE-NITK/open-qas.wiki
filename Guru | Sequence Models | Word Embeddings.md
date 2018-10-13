## Word Embeddings
 * Normal vocabulary encoding doesn't help identify the relation between two words.
 * We want a way to identify `man` and `woman` are opposites and `apple` and `orange` are similar because they're fruits.
 * So we create multiple features per word. And give each feature a number. For instance, a `gender` feature may exist where `man` gets a `-1` value and woman geta a `+1` value. This is merely an example. We'll have algorithms to optimize this entire process just like we do for neural network weights.
 * Embeddings would train on large embeddings of unlabelled text. 
 * A general word embedding usecase would look something like this.
 ![](img/embed1.png)
 * Word analogies can be made by taking the difference of their embedding vectors. 
    * `Man:Woman :: King:?`
    * `eMan - eWoman = eKing - e?`
    * Compare the vector difference between man-woman and king-queen
    * Find a word W such that the cost between the embedding differences is minimum. 
    * `sim(eW, eKing - eMan + eWoman)` should meadure the similarity between the two words.
    * The most common similarity used is Cosine similarity.
        ```
            sim(u,v) = (u_t.V)/(|u||V|)
        ```
 * The Embedding Matrix has dimensions `[features * vocab_size]`. If E is the embedding matrix, then `E_6250 = E . O_6250`. `E_6250` represents the corresponding Embedding column for the 6250th word in the vocabulary. `O_6250` is a one hot vector for the 6250th word. 

 ## Learning Word Embeddings
 ### Traditional Neural Network
  * Get the Embedding vectors for every word in the sentence.
  * Use the vectors as input for a softmax layer. The softmax layer will have its' own parameters. 
  * A _historical window_ for the words. Take n words at a time instead of an entire sentence. Sentences have varying lengths. This is also the _context_ that the algorithm is given to make a prediction. 
  * The Matrix `E` and the softmax layer parameters become the parameters for backprop. So we perform gradient descent to maximize the probability of the required output in the training set.
  * Works pretty well. Because the algorithm is incentivized to learn the relations between words. Recognizing similar words would allow it to make better predictions later on.
  * The _context_ could also be 4 words on the left and the right. Or any word in the sentence. The _context_ could be the previous word or any nearby word in a sentence. The _nearby_ word model is what's used in a _skipgram_ model used by Word2Vec. While using a historical window is good for a language model, other types of contexts also work really well for learning word embeddings.
### Word2Vec
 * Computationally inexpensive and faster
 #### SkipGram Model
 * Randomly pick a word to be the context. And randomly pick a word to be the target word. 
 > Given a context word, predict what a randomly chosen word (target word) is in a given window.
 * Use the above supervised learning problem to build good word emeddings. 
 > O_c -> E -> e_c -> Softmax -> y_hat  
 >  
 >![](img/embed2.png)
 * This is the SkipGram model.
 * The problem with using a softmax classifier like the one above is because of the sum over the entire vocabulary. This takes too long.
 * A better way is using heirarchial classifiers. 
    * Instead of having one classifier for the entire vocabulary, use a binary tree structure where every node is a classifier. 
    * The top node would tell if the target word would belong to the first half of the vocabulary or the second half of the vocabulary. 
    * This would be in logarithmic time.
    * We could even skew the tree to have more common words on top and less common words deeper in the tree. This would improve the speed even further.
 * How do you sample context c?
    * We can't randomly sample because there are some words that occur very frequently (the, to, of, a..etc). Randomly sampling would cause frequent updates to the embedding matrix for these words but not for the less common but more useful words like orange, apple or durin.
    * We use other heuristics for sampling. 
 #### Negative Sampling
 > Given a pair of words, do the pair of words form a context-target pair?
 > Orange and Juice would form a positive pair.
 > Orange and King would be a negative pair.
 >
 > Orange and Juice => 1
 > Orange and Book, King, The, Of => 0
 * To generate this data set, pick a context word and a target word nearby in the same sentence, and give them a label 1. The pick K random words from the dictionary and label it 0.
 * So, we ask the algorithm, did I get these pair of words by taking them from the same sentence or by taking a random word from the dictionary.
 * K = 5 to 20 for small datasets. 2 to 5 for larger datasets. For every positive example, we have K negative examples.
 * Use a simple logistic regression model to train it.
    * We basically would have N binary classifiers, where N is the size of the vocabulary. But instead of training all N of them at the same time, we train the actual target node and K random nodes. 
    * This is pretty cheap to compute.
 * This is _Negative Sampling_. Because we choose K random negative words. 
    * Sample according to how often different words occurs. Which is trash.
    * Samply uniformly randomly. Which has the same problem as before.
    * Take somewhere in between. The 0.75 power heuristic.
    > ![](img/embed3.png)  
    > Experimentally found. Don't ask questions. Just roll with it.

> INDIVIDUAL ROWS OF THE EMBEDDING MATRIX CANNOT HAVE HUMAN MEANING ATTACHED TO THEM.