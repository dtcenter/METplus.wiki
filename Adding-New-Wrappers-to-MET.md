* Create the new wrapper in the METplus/ush directory and name it to reflect the wrapper's function.
    e.g.: new_example_wrapper.py


* Open the file for editing and change the name of the class to reflect the wrapper's function (in camel case).  Following the example above, you would rename your class:

     class NewExampleWrapper(CommandBuilder)


* Modify the init function to initialize NewExample from its base class (CommandBuilder), and to set the name and path to the MET application you are wrapping:

        def __init__(self, p, logger):

            super(NewExampleWrapper, self).__init__(p, logger)

            self.app_path = os.path.join(self.p.getdir('MET_INSTALL_DIR'), 'bin/new_example')

            self.app_name = os.path.basename(self.app_path)


    **NOTE**: 'bin/new_example' is the path to the MET tool being wrapped

* Override the _run_at_time_once_ method if you are looping over forecast leads (LEAD_SEQ in the MET+ config file) for each initialization time.  Otherwise, override the _run_at_time_ method.  This is where the logic for building the MET command resides.  Utilize the methods your wrapper inherits from the CommandBuilder parent/base class to set information such as input file, output file, param file, etc.  Refer to the command_builder.py code in the METplus/ush
directory for more information. You can also override some of the methods in command_builder.py or implement your own methods that are specific to your wrapper .

        def run_at_time_once(self, valid_time, level, compare_var):

        ...

            self.add_input_file(inputfile)

            self.add_input_file(self.p.getstr('config', 'VERIFICATION_GRID'))

        ...

            self.set_output_path(os.path.join(regrid_dir, regrid_file))

        ...

            self.add_arg("-field 'name=\"{:s}\";level=\"(*,*)"\";"'.format(field_name))

            self.add_arg("-method BUDGET")

            self.add_arg("-width 2")

            self.add_arg("-name " + field_name)

* Once you have provided all the necessary information to create the MET command, run _self.get_command()_ to verify that the command your wrapper generated is well-formed.  You may need to override get_command() in your wrapper if your MET application is different from the example.  For instance, some MET tools require flags such as -f to precede the input filename.  You can override _get_command_ in the wrapper to prepend the required flag to the filename in your constructed MET command.  

* Call _self.build()_ to run the command, followed by _self.clear()_ to prevent inadvertently reusing/re-running commands that were previously created.

* Update the METplus/ush/master_metplus.py file to recognize your wrapper by adding an import statement:

      from new_example_wrapper import NewExampleWrapper

* To allow your use case to use your wrapper, assign the wrapper name to PROCESS_LIST:

        [config]

         ...

         PROCESS_LIST = NewExample


    **NOTE:** Do not include the text "Wrapper" at the end of your wrapper name. 
     The PROCESS_LIST is located under the [config] section header in your use case and/or example configuration file.         

     Your use case/example configuration file is located in a directory structure like the following:

         METplus/parm/use_cases/your_use_case/your_use_case.conf 

          or 

         METplus/parm/use_cases/your_use_case/examples/specific_example1.conf 



