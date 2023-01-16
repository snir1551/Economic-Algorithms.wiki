
## Example1:

<pre>
input: preferences = [[[[1, 2, 0], [2, 1, 0], [1, 2, 0]]]] <br/>
trading_circles_algorithm(preferences) <br/>
output: ['citizen1 -> home2, citizen2 -> home1', 'citizen0 -> home0'] <br/>
</pre>

See it in an axis system:

![image](https://user-images.githubusercontent.com/58264273/212755816-943b6743-d26b-42c3-b45e-0e03d22aa7bb.png)

## Example2:

<pre>
input: preferences = [[[[1, 2, 0], [2, 1, 0], [1, 2, 0]]]] 

trading_circles_algorithm(preferences)

output: ['citizen1 -> home2, citizen2 -> home1', 'citizen0 -> home0']
</pre>
See it in an axis system:

![image](https://user-images.githubusercontent.com/58264273/212756992-b4608d13-0699-464c-95cf-803a5f19fc85.png)

## Example 3

<pre>
input: preferences = [[[[3, 7, 1, 5, 6, 4, 2, 0], [1, 0, 2, 3, 4, 5, 6, 7], [7, 6, 5, 4, 3, 2, 1, 0], [1, 2, 3, 4, 5, 6, 7, 0], 
                        [3, 2, 1, 0, 4, 5, 6, 7], [6, 5, 4, 3, 2, 1, 0, 7], [4, 3, 2, 1, 0, 5, 6, 7], [5, 4, 3, 2, 1, 0, 7, 6]]]]

trading_circles_algorithm(preferences)

output: ['citizen1 -> home1', 'citizen3 -> home2, citizen2 -> home7, citizen7 -> home5,
          citizen5 -> home6, citizen6 -> home4, citizen4 -> home3', 'citizen0 -> home0']

</pre>

See it in an axis system:

![image](https://user-images.githubusercontent.com/58264273/212758827-07099444-dbac-43ff-a66c-a0045feba9a2.png)

