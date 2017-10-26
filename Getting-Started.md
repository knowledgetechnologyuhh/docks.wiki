First, create a new directory:

    mkdir docks_tutorial
    cd docks_tutorial
Clone docks:

    git clone https://github.com/knowledgetechnologyuhh/docks

Open Eclipse and set the workspace to docks_tutorial.
Import the docks project using:
    
    File > General > Existing Projects into Workspace > Browse > Select docks > ok > Finish
Create a new Java Project in the workspace:
    
    File > New > Java Project

Link the docks project to your new project:
    
    Right click on new project > Properties > Java Build Path > Projects > Select docks > ok > ok
Create a new class, e.g. "Example" for the tutorial that contains the main method.

# Tutorial 1: Calibrate your Microphone
Before working with Speech Recognition, you need to calibrate your microphone.
This can be done using PulseAudio's volume control.
Open a terminal and type:

    pavucontrol
Select "Input Devices" and set the green arrow to set the correct microphone as default.
There is a bar indicating the current volume the microphone is capturing. Adjust the volume
so that there is only activity when you are speaking. Leave the window open while you continue
with you the tutorial.

Now, copy the following code to your example class:

    import info.knowledgeTechnology.docks.Frontend.LocalMicrophone;
    import info.knowledgeTechnology.docks.Frontend.MicrophoneCalibrator;
    import info.knowledgeTechnology.docks.Frontend.VoiceActivityDetector;

    public class Example {

	//microphone calibration
	public static void tutorial_1()
	{
		//initializes a voice activity detector connected to the local microphone
		VoiceActivityDetector vac = new VoiceActivityDetector( new LocalMicrophone(), LocalMicrophone");
		
		//runs a calibration test
		//records an audio file of the data coming from the voice activity detector
		//you can find it at tmp/audio_calibration/test.wav
		//feel free to analyse it with e.g. Audacity
		System.out.println("You can speak now!");
		MicrophoneCalibrator.calibrate(vac);
	}	
	
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		tutorial_1();
	}

    }

When running the class, the Console output should be:

    You can speak now!

Now speak a test sentence using the same volume that you want to speak to the microphone later.
The output of the console should be something like this:

    read 3840
    read 3840
    read 3840
    read 3840
    read 3840
    read 3840
    read 3840
    read 3840
    read 3840
    read 3840
    generated test audio file in:
    tmp/audio_calibration/test.wav
    playing audiofile, you should here your voice...
	
If "read" is not appearing, the microphone is too low or not activated, if the "read" does not stop, the microphone is too high and gets activated by background noise. You can analyse the file that was created using Audacity.

The following image shows a recording with a microphone that is set too high:
![too high volume](https://github.com/knowledgetechnologyuhh/docks/blob/master/doc/too_high_volume.png)

The following image shows a recording with a microphone that is set too low:
![too low volume](https://github.com/knowledgetechnologyuhh/docks/blob/master/doc/too_low_volume.png)

The following image shows a recording with a microphone that looks acceptable:
![good volume](https://github.com/knowledgetechnologyuhh/docks/blob/master/doc/good_volume.png)

Also, play the audio you created, the Voice Activity Detection (VAD) should have cut off silence parts at the beginning and at the end. If the microphone is calibrated correctly, there should be a minimum of silence at beginning and end of the audio file and there should be no speech cut off. If speech is cut off, the volume is too low, if there is too much silence at the beginning or end, the microphone is too high.

# Tutorial 2: Try out Google's Speech Recognition
This tutorial will test Google's speech recognition. Copy the following code to your example class and run it.
After you finished testing, make sure you stop the program using the red box next to the console.

	import info.knowledgeTechnology.docks.Data.Result;
	import info.knowledgeTechnology.docks.Frontend.LocalMicrophone;
	import info.knowledgeTechnology.docks.Frontend.VoiceActivityDetector;
	import info.knowledgeTechnology.docks.Recognizer.RawGoogleRecognizer;
	
	public class Example {
	
		//trying out Google's speech recognition
		public static void tutorial_2()
		{
	
			//initialize Google speech recognizer
			String key = "AIzaSyBOti4mM-6x9WDnZIjIeyEU21OpBXqWBgw";
			RawGoogleRecognizer rawGoogle = new RawGoogleRecognizer(key);
			
			// load voice activity detection
			VoiceActivityDetector vac = new VoiceActivityDetector(
					new LocalMicrophone(), "LocalMicrophone");
			
			Result r;
			String rawGoogleResult;
			
			
			while (true) {
				System.out.println("Recording...");
				
				//starts a recording at the voice activity detector and sends the audio data to Google
				//r contains the result coming from Google
				r = rawGoogle.recognize(vac);
				if(r!=null)
					rawGoogleResult = r.getBestResult();
				else
					rawGoogleResult = "";
				System.out.println("Raw Google: " + rawGoogleResult);
			}
		}
		
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_2();
		}
	
	}



# Tutorial 3: Create your Config
This tutorial will create a new config for you. The config is called "pizzeria".
The folder can be found at config/
	
	import info.knowledgeTechnology.docks.Utils.ConfigCreator;
	
	public class Example {
		//creating your own configuration
		public static void tutorial_3()
		{
			String configname = "pizzeria";
			
			//this creates a new configuration in config/pizzeria/
			ConfigCreator.createConfigFolders(configname);
		}
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_3();
		}
	
	}

# Tutorial 4: Create your Sentence List
This tutorial will create a new sentence list for you. It is located
in config/pizzeria/docks_sentence_list.txt
Feel free to adapt it. The sentence list is a list of possible results you
want to get returned from the speech recognition. It is very robust, but
not very flexible as only the results contained in the list are possible.

	import info.knowledgeTechnology.docks.Utils.ConfigCreator;
	
	public class Example {
		//creating a sentence list
		public static void tutorial_4()
		{
			String configname = "pizzeria";
			
			//this creates a default sentence list
			//you can find it at config/pizzeria/docks_sentence_list.txt
			//feel free to add other sentences you want to recognize
			ConfigCreator.createDefaultSentenceList(configname);		
		}
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_4();
		}
	
	}
	
# Tutorial 5: Try out your Sentence List
In this tutorial, you will test the sentence list you just created.
Speak some of the sentences from the list into the microphone and check if they are recognized correctly.
Make sure you stop the program afterwards using the red box next to the console.

	import info.knowledgeTechnology.docks.Data.Result;
	import info.knowledgeTechnology.docks.Frontend.LocalMicrophone;
	import info.knowledgeTechnology.docks.Frontend.VoiceActivityDetector;
	import info.knowledgeTechnology.docks.PostProcessor.SentencelistPostProcessor;
	import info.knowledgeTechnology.docks.Recognizer.RawGoogleRecognizer;
	
	
	public class Example {
		//testing your sentence list
		public static void tutorial_5()
		{
			String configname = "pizzeria";
			
			// load voice activity detection
			VoiceActivityDetector vac = new VoiceActivityDetector(
					new LocalMicrophone(), "LocalMicrophone");
			
			//initialize Google speech recognizer
			String key = "AIzaSyBOti4mM-6x9WDnZIjIeyEU21OpBXqWBgw";
			RawGoogleRecognizer rawGoogle = new RawGoogleRecognizer(key);
			
			//create a sentence list postprocessor
			SentencelistPostProcessor spc = new SentencelistPostProcessor(configname ,"docks_sentence_list.txt", 1);
			
			
			Result r;
			String rawGoogleResult;
			float rawGoogleConfidence;
			String sentenceListResult;
			float sentenceListConfidence;
			
			while (true) {
				System.out.println("Recording...");
				
				rawGoogleResult = "";
				rawGoogleConfidence = 0.0f;
				sentenceListResult = "";
				sentenceListConfidence = 0.0f;
				
				//starts a recording at the voice activity detector and sends the audio data to Google
				//r contains the result coming from Google
				r = rawGoogle.recognize(vac);
				if(r!=null)
				{
					rawGoogleResult = r.getBestResult();
					rawGoogleConfidence = r.getConfidence();
					
					//now postprocess the result from google
					r = spc.recognizeFromResult(r);
					
					if(r!=null)
					{
						sentenceListResult = r.getBestResult();
						sentenceListConfidence = r.getConfidence();
					}
						
				}
				
				System.out.println("Raw Google: " + rawGoogleResult);
				System.out.println("Confidence: " + rawGoogleConfidence);
				System.out.println("Sentence List: " + sentenceListResult);
				System.out.println("Confidence: " + sentenceListConfidence);
			}
			
			
		}
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_5();
		}
	
	}

# Tutorial 6: Create your Word List
In this tutorial you will create a word list. The word list is used to match each word coming
from Google's speech recognition against it. This way, the vocabulary of the output will be restricted
to the word list. The word list file is located at config/pizzeria/docks_word_list.txt

	import info.knowledgeTechnology.docks.Utils.ConfigCreator;
	
	public class Example {
		//creating a word list
		public static void tutorial_6()
		{
			String configname = "pizzeria";
			
			//this creates a default word list
			//you can find it at config/pizzeria/docks_word_list.txt
			//feel free to add other words you want to recognize
			ConfigCreator.createDefaultWordList(configname);		
		}
			
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_6();
		}
	
	}
	
# Tutorial 7: Generate a Word List from Sample Data
You can also generate a word list. E.g. you can use the sentence list you created before to generate a word list.

	import info.knowledgeTechnology.docks.Utils.ConfigCreator;
	
	public class Example {
		//generating a word list
		public static void tutorial_7()
		{
			
			//it is also possible to generate a word list from a given set of
			//example sentences. We can use our sentence list as example
			//sentences to generate a word list:
			ConfigCreator.createWordListFromExampleSentences("config/pizzeria/docks_sentence_list.txt", 
					"config/pizzeria/docks_word_list.txt");
			//feel free to add other words you want to recognize
		}
			
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_7();
		}
	
	}
	
# Tutorial 8: Try out your Word List
In this tutorial you will try out your word list. The results of Google's speech recognition will be repaired word by word using your word list. This will restrict the results to the vocabulary you specified in the word list. Make sure you stop the program using the red box next to the console afterwards.

	import info.knowledgeTechnology.docks.Data.Result;
	import info.knowledgeTechnology.docks.Frontend.LocalMicrophone;
	import info.knowledgeTechnology.docks.Frontend.VoiceActivityDetector;
	import info.knowledgeTechnology.docks.PostProcessor.WordlistPostProcessor;
	import info.knowledgeTechnology.docks.Recognizer.RawGoogleRecognizer;
	
	public class Example {
		//testing your word list
		public static void tutorial_8()
		{
			String configname = "pizzeria";
			
			// load voice activity detection
			VoiceActivityDetector vac = new VoiceActivityDetector(
					new LocalMicrophone(), "LocalMicrophone");
			
			//initialize Google speech recognizer
			String key = "AIzaSyBOti4mM-6x9WDnZIjIeyEU21OpBXqWBgw";
			RawGoogleRecognizer rawGoogle = new RawGoogleRecognizer(key);
			
			//create a word list postprocessor
			WordlistPostProcessor wlp = new WordlistPostProcessor(configname, "docks_word_list.txt",1);
			
			
			Result r;
			String rawGoogleResult;
			float rawGoogleConfidence;
			String wordListResult;
			float wordListConfidence;
			
			while (true) {
				System.out.println("Recording...");
				
				rawGoogleResult = "";
				rawGoogleConfidence = 0.0f;
				wordListResult = "";
				wordListConfidence = 0.0f;
				
				//starts a recording at the voice activity detector and sends the audio data to Google
				//r contains the result coming from Google
				r = rawGoogle.recognize(vac);
				if(r!=null)
				{
					rawGoogleResult = r.getBestResult();
					rawGoogleConfidence = r.getConfidence();
					
					//now postprocess the result from google
					r = wlp.recognizeFromResult(r);
					
					if(r!=null)
					{
						wordListResult = r.getBestResult();
						wordListConfidence = r.getConfidence();
					}
						
				}
				
				System.out.println("Raw Google: " + rawGoogleResult);
				System.out.println("Confidence: " + rawGoogleConfidence);
				System.out.println("Word List: " + wordListResult);
				System.out.println("Confidence: " + wordListConfidence);
			}
			
			
		}
			
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_8();
		}
	
	}
	
# Tutorial 9: Create your own N-gram model
In this tutorial you will create an n-gram model. It is a statistical language model that predicts
the next word using the word before. N-gram models are generated from sample data.
The training data is contained inside the file config/pizzeria/docks_ngram_training_sentences.txt
If you want to edit the training data, edit this file and rerun the method "ConfigCreator.createNgramModelFromExampleSentences(...)" from below.

	import info.knowledgeTechnology.docks.Utils.ConfigCreator;
	
	public class Example {

		//creating an n-gram model
		public static void tutorial_9()
		{
			String configname = "pizzeria";
			

			//first, a new configuration xml is created:
			ConfigCreator.createXmlConfig(configname, "docks_ngram");
			//you can find it at config/pizzeria/docks_ngram.xml

			//to create an n-gram model, you always need example sentences
			//we can you our sentence list to generate an n-gram model
			ConfigCreator.createDefaultNgramTrainingSentences(configname);
			//this creates a list of training sentences. feel free to change
			//the sentences. you find them in config/pizzeria/docks_ngram_training_sentences.txt
			
			//now, a new ngram model can be created from the training sentences:
			ConfigCreator.createNgramModelFromExampleSentences("config/pizzeria/docks_ngram_training_sentences.txt", 
				configname, "docks_ngram");
			
			//the generated file are located in config/pizzeria/model/
			//it contains:
			//docks_ngram.dic: the dictionary containing the words and their phoneme representation
			//docks_ngram.sent: the preprocessed training data 
			//docks_ngram.vocab: the vocabulary
			//docks_ngram.lm: the language model
			
		}
			
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_9();
		}
	
	}

# Tutorial 10: Try out your N-gram Model
In this tutorial you will use the n-gram model you created to postprocess the results coming from Google.
This method should work better than the word list postprocessor. Make sure you stop the program afterwards using the red box next to the console. DOCKS supports bigrams at the moment, trigrams will be added soon.

	import info.knowledgeTechnology.docks.Data.Result;
	import info.knowledgeTechnology.docks.Frontend.LocalMicrophone;
	import info.knowledgeTechnology.docks.Frontend.VoiceActivityDetector;
	import info.knowledgeTechnology.docks.PostProcessor.SphinxBasedPostProcessor;
	import info.knowledgeTechnology.docks.Recognizer.RawGoogleRecognizer;
	
	public class Example {
	
		//testing your ngram model
		public static void tutorial_10()
		{
			String configname = "pizzeria";
			
			// load voice activity detection
			VoiceActivityDetector vac = new VoiceActivityDetector(
					new LocalMicrophone(), "LocalMicrophone");
			
			//initialize Google speech recognizer
			String key = "AIzaSyBOti4mM-6x9WDnZIjIeyEU21OpBXqWBgw";
			RawGoogleRecognizer rawGoogle = new RawGoogleRecognizer(key);
			
			//create an ngram model postprocessor
			final SphinxBasedPostProcessor ngramPostProcessor = new SphinxBasedPostProcessor(configname,"docks_ngram");
			
			
			Result r;
			String rawGoogleResult;
			float rawGoogleConfidence;
			String ngramResult;
			float ngramConfidence;
			
			while (true) {
				System.out.println("Recording...");
				
				rawGoogleResult = "";
				rawGoogleConfidence = 0.0f;
				ngramResult = "";
				ngramConfidence = 0.0f;
				
				//starts a recording at the voice activity detector and sends the audio data to Google
				//r contains the result coming from Google
				r = rawGoogle.recognize(vac);
				if(r!=null)
				{
					rawGoogleResult = r.getBestResult();
					rawGoogleConfidence = r.getConfidence();
					
					//now postprocess the result from google
					r = ngramPostProcessor.recognizeFromResult(r);
					
					if(r!=null)
					{
						ngramResult = r.getBestResult();
	
					}
						
				}
				
				System.out.println("Raw Google: " + rawGoogleResult);
				System.out.println("Confidence: " + rawGoogleConfidence);
				System.out.println("Ngram: " + ngramResult);
	
			}
			
			
		}
		
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_10();
		}
	}
	
# Tutorial 11: Create your Grammar
In this tutorial you will learn how to create a grammar. It is a finite state grammar.
The syntax to create the grammar is called JSGF. You can read more about it here:
http://homepages.abdn.ac.uk/k.vdeemter/pages/teaching/NLP/practicals/JSGFGrammar.html
If that page is down, just google for JSGF. The generated grammar can be found at: config/pizzeria/model/docks_grammar.gram

Feel free to edit it. If you want to use it for speech recognition, run the "ConfigCreator.updateGrammar(...)"
after you finished editing.

	import info.knowledgeTechnology.docks.Utils.ConfigCreator;

	public class Example {
	
		//creating a grammar
		public static void tutorial_11()
		{
			String configname = "pizzeria";
			

			//first, a new configuration xml is created:
			ConfigCreator.createXmlConfig(configname, "docks_grammar");
			//you can find it at config/pizzeria/docks_grammar.xml

			//now, a default grammar can be created
			//you can find it in config/pizzeria/model/docks_grammar.gram
			ConfigCreator.createDefaulGrammar(configname);
			//feel free to edit the grammar
			//read about jsgf grammars:
			//http://cmusphinx.sourceforge.net/doc/sphinx4/edu/cmu/sphinx/jsgf/JSGFGrammar.html
			
			//if you want to use the grammar to recognize speech, some files have to be created
			//after you have changed the grammar
			ConfigCreator.updateGrammar(configname,"docks_grammar");
			//the generated files are located in config/pizzeria/model/
			//it contains:
			//docks_grammar.dic: the dictionary containing the words and their phoneme representation
			//docks_grammar.vocab: the vocabulary

			
		}
		
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_11();
		}
	}

# Tutorial 12: Try out your Grammar
In this tutorial, you learn how to postprocess the results from Google using the grammar you created.
Stop the program using the red box next to the console afterwards.
	
	import info.knowledgeTechnology.docks.Data.Result;
	import info.knowledgeTechnology.docks.Frontend.LocalMicrophone;
	import info.knowledgeTechnology.docks.Frontend.VoiceActivityDetector;
	import info.knowledgeTechnology.docks.PostProcessor.SphinxBasedPostProcessor;
	import info.knowledgeTechnology.docks.Recognizer.RawGoogleRecognizer;
	
	public class Example {
	
		//testing your grammar
		public static void tutorial_12()
		{
			String configname = "pizzeria";
			
			// load voice activity detection
			VoiceActivityDetector vac = new VoiceActivityDetector(
					new LocalMicrophone(), "LocalMicrophone");
			
			//initialize Google speech recognizer
			String key = "AIzaSyBOti4mM-6x9WDnZIjIeyEU21OpBXqWBgw";
			RawGoogleRecognizer rawGoogle = new RawGoogleRecognizer(key);
			
			//create an ngram model postprocessor
			final SphinxBasedPostProcessor grammarPostProcessor = new SphinxBasedPostProcessor(configname,"docks_grammar");
			
			
			Result r;
			String rawGoogleResult;
			float rawGoogleConfidence;
			String grammarResult;
			float grammarConfidence;
			
			while (true) {
				System.out.println("Recording...");
				
				rawGoogleResult = "";
				rawGoogleConfidence = 0.0f;
				grammarResult = "";
				grammarConfidence = 0.0f;
				
				//starts a recording at the voice activity detector and sends the audio data to Google
				//r contains the result coming from Google
				r = rawGoogle.recognize(vac);
				if(r!=null)
				{
					rawGoogleResult = r.getBestResult();
					rawGoogleConfidence = r.getConfidence();
					
					//now postprocess the result from google
					r = grammarPostProcessor.recognizeFromResult(r);
					
					if(r!=null)
					{
						grammarResult = r.getBestResult();
					}
						
				}
				
				System.out.println("Raw Google: " + rawGoogleResult);
				System.out.println("Confidence: " + rawGoogleConfidence);
				System.out.println("Grammar: " + grammarResult);
				
			}
			
			
		}
		
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			tutorial_12();
		}
	}
