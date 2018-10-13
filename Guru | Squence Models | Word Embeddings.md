## Word Embeddings
 * Normal vocabulary encoding doesn't help identify the relation between two words.
 * We want a way to identify `man` and `woman` are opposites and `apple` and `orange` are similar because they're fruits.
 * So we create multiple features per word. And give each feature a number. For instance, a `gender` feature may exist where `man` gets a `-1` value and woman geta a `+1` value. This is merely an example. We'll have algorithms to optimize this entire process just like we do for neural network weights.
 * Embeddings would train on large embeddings of unlabelled text. 
 ![](img/embed1.png)