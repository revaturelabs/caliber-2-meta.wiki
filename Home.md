Welcome to the caliber-2-meta wiki!

Coding Conventions:

(Note: Move these somewhere more permanent)

-> write every variable in lowerCamelCase.

-> make the class names UpperCamelCase.

-> don't use variable names with shortcuts, ex.
   *  @Autowirted
   *  private BatchService bs;  should be,
   *  @Autowirted
   *  private BatchService batchService; 

-> name evey methods and functions so that the represent that they do. Ex.
   *  if you are getting all trainer from inside a method name it - getAllTrainers() / fetchAllTrainers()
   *  for getting single trainer by id use - getTrainer(int id) / fetchTrainer(int id)

-> make  the list of the models names prural. Ex.
   *  List<Trainer> trainers = new ArrayList<>();

-> make single models singular. Ex.
   *  Trainer trainer = new Trainer();

Further Documentation: https://google.github.io/styleguide/javaguide.html

