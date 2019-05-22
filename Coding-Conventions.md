# Coding Conventions:

1. write every variable in lowerCamelCase.

2. make the class names UpperCamelCase.

3. don't use variable names with shortcuts, ex.
   *  @Autowirted
   *  private BatchService bs;  should be,
   *  @Autowirted
   *  private BatchService batchService; 

4. name evey methods and functions so that the represent that they do. Ex.
   *  if you are getting all trainer from inside a method name it - getAllTrainers() / fetchAllTrainers()
   *  for getting single trainer by id use - getTrainer(int id) / fetchTrainer(int id)

5. make  the list of the models names prural. Ex.
   *  List<Trainer> trainers = new ArrayList<>();

6. make single models singular. Ex.
   *  Trainer trainer = new Trainer();

Further Documentation: https://google.github.io/styleguide/javaguide.html

