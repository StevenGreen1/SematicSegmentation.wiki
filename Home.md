# Welcome to the SematicSegmentation wiki!

## Training 
These scripts are setup to run on a GPU with PyTorch : torch version 1.0.1.post2 and torchvision version 0.2.1.

Training run via python Train.py.  In this script the input images are read in and passed through the training network.  At various stages of the training a picture is made of the generated output for a given event (every 1 in 400 images).  

The convert.py script is needed because a model trained on a GPU, producing a model.pt file that is read in via the PyTorch c++ API, will not initially work on a CPU. To convert this you will need to use a CPU with the same torch (and torchvision) versions to read in unet.pkl (or similar name if different model) file produced in the initial training.  If you specify that you're working on a CPU (https://github.com/StevenGreen1/SematicSegmentation/blob/master/convert.py#L42) you can read in the pkl file on a CPU.  Then you can save a .pt file (that will work in the c++ API) as long as you read in a single example image and pass it through the network once as is done in this script.

## Using the Model in Pandora
In LArSoft you can use the following command to setup a PyTorch version that will work with this script : setup libtorch v1_0_1 -f Linux64bit+3.10-2.17 -q e17:prof

The setup script I used contained the following lines : 
``source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh

export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=softpipe
export DRAW_USE_LLVM=0

setup gcc v7_3_0 -f Linux64bit+3.10-2.17
setup git v2_4_6 -f Linux64bit+3.10-2.17
setup python v2_7_13d -f Linux64bit+3.10-2.17

setup eigen v3_3_3
setup root v6_16_00 -f Linux64bit+3.10-2.17 -q e17:prof
setup libtorch v1_0_1 -f Linux64bit+3.10-2.17 -q e17:prof
setup cmake v3_14_3 -f Linux64bit+2.6-2.12``

A version of Pandora using this trained model can be found here : https://github.com/StevenGreen1/PandoraPFA/tree/feature/PyTorchTrkShwId

When building this code you need to point cmake to the torch libraries.  To do this run `export PATH_TO_TORCH="/cvmfs/uboone.opensciencegrid.org/products/libtorch/v1_0_1/Linux64bit+3.10-2.17-e17-prof/lib/python2.7/site-packages/torch"` and then when running the cmake steps for PandoraPFA and LArReco include `-DCMAKE_PREFIX_PATH="${PATH_TO_TORCH}/share/cmake"`.  

e.g. for PandoraPFA : 
`cmake -DCMAKE_PREFIX_PATH="${PATH_TO_TORCH}/share/cmake" -DPANDORA_MONITORING=ON -DPANDORA_EXAMPLE_CONTENT=OFF -DPANDORA_LAR_CONTENT=ON -DPANDORA_LC_CONTENT=OFF -DCMAKE_CXX_FLAGS="-std=c++17 -Wno-implicit-fallthrough" .. `

Inside this version of PandoraPFA, feature branches of the PandoraSDK and LArContent are used.  The feature branch of the SDK containing a calo hit properties map that could be used for quickly adding hit based properties.  Long term, useful properties should be made clear member variables. The LArContent feature branch contains a hit based track shower id setting algorithm in the LArDeepLearning folder. This reads in the input images and sets the IsTrack or IsShower key in the properties map that can then be used downstream in the reconstruction.

Furthermore, inside this feature branch we have deep learning versions of the cluster and pfo characterisation algorithms that work by simply counting whether a cluster contains more shower or track like hits.  I have also adapted the SimpleClusterCreation algorithm to have options that make it consider only shower like identified hits.  

These branches are all works in progress so apologies for their ugliness! 

## Example Settings & Model
In this repository there are also PandoraSettings folders containing the xml files that I used for testing and training this hit based track shower ID.  There is also a Model folder containing a .pt that will run on a CPU.  It was the model discussed in the presentation in the talks folder.

Note that only hits in the initial Pandora instance have the hit based track shower id set in this method.  For other Pandora instances you must access the parent calo hit (i.e. the associated one in the master algorithm) to get the id.

## Image Creation
When running the training script you get a text file with the hit positions and MC particle id (that created the hit) in.  To convert these to the pictures needed as an input to PyTorch see the image creation folder.  The Image.py script will build the input and truth images based on these text files.  The merge.sh script joins the input and truth images together as expected by the PyTorch training script.  An example input, truth and merge script is shown also in that folder. 