# Welcome to the SematicSegmentation wiki!

These scripts are setup to run on a GPU with PyTorch : torch version 1.0.1.post2 and torchvision version 0.2.1.

Training run via python Train.py.  In this script the input images are read in and passed through the training network.  At various stages of the training a picture is made of the generated output for a given event (every 1 in 400 images).  

The convert.py script is needed because a model trained on a GPU, producing a model.pt file that is read in via the PyTorch c++ API, will not initially work on a CPU. To convert this you will need to use a CPU with the same torch (and torchvision) versions to read in unet.pkl (or similar name if different model) file produced in the initial training.  If you specify that you're working on a CPU (https://github.com/StevenGreen1/SematicSegmentation/blob/master/convert.py#L42) you can read in the pkl file on a CPU.  Then you can save a .pt file (that will work in the c++ API) as long as you read in a single example image and pass it through the network once as is done in this script.

In LArSoft you can use the following command to setup a PyTorch version that will work with this script : setup libtorch v1_0_1 -f Linux64bit+3.10-2.17 -q e17:prof

A version of Pandora using this trained model can be found here : https://github.com/StevenGreen1/PandoraPFA/tree/feature/PyTorchTrkShwId

Inside this version of PandoraPFA, feature branches of the PandoraSDK and LArContent are used.  The feature branch of the SDK containing a calo hit properties map that could be used for quickly adding hit based properties.  Long term, useful properties should be made clear member variables. The LArContent feature branch contains a hit based track shower id setting algorithm in the LArDeepLearning folder. This reads in the input images and sets the IsTrack or IsShower key in the properties map that can then be used downstream in the reconstruction.

Furthermore, inside this feature branch we have deep learning versions of the cluster and pfo characterisation algorithms that work by simply counting whether a cluster contains more shower or track like hits.  I have also adapted the SimpleClusterCreation algorithm to have options that make it consider only shower like identified hits.  

These branches are all works in progress so apologies for their ugliness! 

In this repository there are also PandoraSettings folders containing the xml files that I used for testing and training this hit based track shower ID.  There is also a Model folder containing a .pt that will run on a CPU.  It was the model discussed in this presentation : https://www.hep.phy.cam.ac.uk/~sg568/DUNECollaborationMeeting_Green_2019_9_24.pdf 