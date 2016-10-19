#It's very simple to use this class, which can be described as the following three steps:
1. add this class into your project
the likely procedure may be:
__*add*__ ->__*add existing files*__->__*choose the three files*__, which are DICOMViewerWidget.cpp,DICOMViewerWidget.h and DICOMViewerWidget.ui
2. instance an object of this class
firstly include the head file by inserting __"#include "DICOMViewerWidget.h""__ in the head file of your project, then instance the object            
    DICOMViewerWidget* viewWidget;                   
    viewWidget = new DICOMViewerWidget(this);        
    QGridLayout* 	layout = new QGridLayout(this);          
	    layout->addWidget(viewWidget);                
   	 ui.centralWidget->setLayout(layout);// add the widget into the mainwindow
3. call the function of the class to open a dir dialog for choosing the dicom file     
    viewWidget->LoadDICOM();