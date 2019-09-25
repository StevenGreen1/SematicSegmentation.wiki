Welcome to the SematicSegmentation wiki!

These scripts are setup to run on a GPU with PyTorch : torch version 1.0.1.post2 and torchvision version 0.2.1.

Training run via python Train.py.  In this script the input images are read in and passed through the training network.  At various stages of the training a picture is made of the generated output for a given event (every 1 in 400 images).  

The convert.py script is needed because a model trained on a GPU, producing a model.pt file that is read in via the PyTorch c++ API, will not initially work on a CPU. To convert this you will need to use a CPU with the same torch (and torchvision) versions to read in unet.pkl (or similar name if different model) file produced in the initial training.  If you specify that you're working on a CPU (https://github.com/StevenGreen1/SematicSegmentation/blob/master/convert.py#L42) you can read in the pkl file on a CPU.  Then you can save a .pt file (that will work in the c++ API) as long as you read in a single example image and pass it through the network once as is done in this script.
