# add_args() works with additional_args

    Code
      test
    Output
       [1] "# updates exiting pkgdown site for a repository"                                                                                                                             
       [2] "# deploys to a branch gh-pages"                                                                                                                                              
       [3] "name: call-update-pkgdown"                                                                                                                                                   
       [4] "# on specifies the build triggers. See more info at https://docs.github.com/en/actions/learn-github-actions/events-that-trigger-workflows"                                   
       [5] "on:"                                                                                                                                                                         
       [6] "  push:"                                                                                                                                                                     
       [7] "    branches: [main]"                                                                                                                                                        
       [8] "# To run this workflow only when relevant files change, add a paths filter (or"                                                                                              
       [9] "# a paths-ignore filter to exclude files) under the push or pull_request"                                                                                                    
      [10] "# triggers above. More details at https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushpull_requestpull_request_targetpathspaths-ignore."
      [11] "# For example:"                                                                                                                                                              
      [12] "#     paths:"                                                                                                                                                                
      [13] "#       - 'DESCRIPTION'"                                                                                                                                                     
      [14] "#       - 'NAMESPACE'"                                                                                                                                                       
      [15] "#       - 'R/**'"                                                                                                                                                            
      [16] "#       - 'man/**'"                                                                                                                                                          
      [17] "#       - 'src/**'"                                                                                                                                                          
      [18] "#       - 'inst/**'"                                                                                                                                                         
      [19] "#       - 'vignettes/**'"                                                                                                                                                    
      [20] "#       - 'pkgdown/**'"                                                                                                                                                      
      [21] "#       - '_pkgdown.yml'"                                                                                                                                                    
      [22] "#       - 'README.md'"                                                                                                                                                       
      [23] "#       - 'NEWS.md'"                                                                                                                                                         
      [24] "#       - '.github/workflows/call-update-pkgdown.yml'"                                                                                                                       
      [25] ""                                                                                                                                                                            
      [26] "# Give the fewest permissions possible. content is necessary."                                                                                                               
      [27] "# https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/controlling-permissions-for-github_token"                                            
      [28] "permissions:"                                                                                                                                                                
      [29] "  contents: write"                                                                                                                                                           
      [30] ""                                                                                                                                                                            
      [31] "jobs:"                                                                                                                                                                       
      [32] "  call-workflow:"                                                                                                                                                            
      [33] "    uses: nmfs-ost/ghactions4r/.github/workflows/update-pkgdown.yml@main"                                                                                                    
      [34] "    with:"                                                                                                                                                                   
      [35] "      additional_args_ubuntu: |"                                                                                                                                             
      [36] "        sudo apt-get update"                                                                                                                                                 
      [37] "        sudo apt-get install -y libcurl4-openssl-dev"                                                                                                                        
      [38] "      additional_args_macos: |"                                                                                                                                              
      [39] "        brew install curl"                                                                                                                                                   
      [40] "      additional_args_windows: |"                                                                                                                                            
      [41] "        tree"                                                                                                                                                                

# add_args() works with txt and prev_line

    Code
      test
    Output
       [1] "# updates exiting pkgdown site for a repository"                                                                                                                             
       [2] "# deploys to a branch gh-pages"                                                                                                                                              
       [3] "name: call-update-pkgdown"                                                                                                                                                   
       [4] "# on specifies the build triggers. See more info at https://docs.github.com/en/actions/learn-github-actions/events-that-trigger-workflows"                                   
       [5] "on:"                                                                                                                                                                         
       [6] "  push:"                                                                                                                                                                     
       [7] "    branches: [main]"                                                                                                                                                        
       [8] "# To run this workflow only when relevant files change, add a paths filter (or"                                                                                              
       [9] "# a paths-ignore filter to exclude files) under the push or pull_request"                                                                                                    
      [10] "# triggers above. More details at https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushpull_requestpull_request_targetpathspaths-ignore."
      [11] "# For example:"                                                                                                                                                              
      [12] "#     paths:"                                                                                                                                                                
      [13] "#       - 'DESCRIPTION'"                                                                                                                                                     
      [14] "#       - 'NAMESPACE'"                                                                                                                                                       
      [15] "#       - 'R/**'"                                                                                                                                                            
      [16] "#       - 'man/**'"                                                                                                                                                          
      [17] "#       - 'src/**'"                                                                                                                                                          
      [18] "#       - 'inst/**'"                                                                                                                                                         
      [19] "#       - 'vignettes/**'"                                                                                                                                                    
      [20] "#       - 'pkgdown/**'"                                                                                                                                                      
      [21] "#       - '_pkgdown.yml'"                                                                                                                                                    
      [22] "#       - 'README.md'"                                                                                                                                                       
      [23] "#       - 'NEWS.md'"                                                                                                                                                         
      [24] "#       - '.github/workflows/call-update-pkgdown.yml'"                                                                                                                       
      [25] ""                                                                                                                                                                            
      [26] "# Give the fewest permissions possible. content is necessary."                                                                                                               
      [27] "# https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/controlling-permissions-for-github_token"                                            
      [28] "permissions:"                                                                                                                                                                
      [29] "  contents: write"                                                                                                                                                           
      [30] ""                                                                                                                                                                            
      [31] "jobs:"                                                                                                                                                                       
      [32] "  call-workflow:"                                                                                                                                                            
      [33] "    uses: nmfs-ost/ghactions4r/.github/workflows/update-pkgdown.yml@main"                                                                                                    
      [34] "    with:"                                                                                                                                                                   
      [35] "      additional_args_ubuntu: |"                                                                                                                                             
      [36] "        sudo apt-get install --only-upgrade libstdc++6"                                                                                                                      
      [37] "      additional_args_macos: |"                                                                                                                                              
      [38] "        brew install curl"                                                                                                                                                   
      [39] "      additional_args_windows: |"                                                                                                                                            
      [40] "        tree"                                                                                                                                                                

# add_build_trigger() works for push_to_all_branches

    Code
      template_txt
    Output
       [1] "# call a workflow that runs covr::codecov() to calculate code coverage, then"                                                                                                
       [2] "# uses octocov to summarize the coverage information and post it as appropriate."                                                                                            
       [3] ""                                                                                                                                                                            
       [4] "# note that a .octocov.yml file in the repository is also necessary."                                                                                                        
       [5] "name: call-calc-cov-summaries"                                                                                                                                               
       [6] "# on specifies the build triggers. See more info at https://docs.github.com/en/actions/learn-github-actions/events-that-trigger-workflows"                                   
       [7] "on:"                                                                                                                                                                         
       [8] "  push:"                                                                                                                                                                     
       [9] "# To run this workflow only when relevant files change, add a paths filter (or"                                                                                              
      [10] "# a paths-ignore filter to exclude files) under the push or pull_request"                                                                                                    
      [11] "# triggers above. More details at https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushpull_requestpull_request_targetpathspaths-ignore."
      [12] "# For example:"                                                                                                                                                              
      [13] "#     paths:"                                                                                                                                                                
      [14] "#       - 'DESCRIPTION'"                                                                                                                                                     
      [15] "#       - 'NAMESPACE'"                                                                                                                                                       
      [16] "#       - 'R/**'"                                                                                                                                                            
      [17] "#       - 'src/**'"                                                                                                                                                          
      [18] "#       - 'tests/**'"                                                                                                                                                        
      [19] "#       - 'inst/**'"                                                                                                                                                         
      [20] "#       - '.github/workflows/call-calc-cov-summaries.yml'"                                                                                                                   
      [21] ""                                                                                                                                                                            
      [22] "# limits permissions to write, as the common use case is for pull requests;"                                                                                                 
      [23] "# this means certain options may not work, but makes the workflow more secure"                                                                                               
      [24] "permissions:"                                                                                                                                                                
      [25] "  pull-requests: write"                                                                                                                                                      
      [26] ""                                                                                                                                                                            
      [27] "jobs:"                                                                                                                                                                       
      [28] "  call-workflow:"                                                                                                                                                            
      [29] "    uses: nmfs-ost/ghactions4r/.github/workflows/calc-cov-summaries.yml@main"                                                                                                

# pinning to a specific version works as expected

    Code
      new_r_cmd_check_lines
    Output
       [1] "# Run r cmd check"                                                                                                                                                           
       [2] "name: call-r-cmd-check"                                                                                                                                                      
       [3] "# on specifies the build triggers. See more info at https://docs.github.com/en/actions/learn-github-actions/events-that-trigger-workflows"                                   
       [4] "on:"                                                                                                                                                                         
       [5] "# [build-trigger-goes-here]"                                                                                                                                                 
       [6] "# To run this workflow only when relevant files change, add a paths filter (or"                                                                                              
       [7] "# a paths-ignore filter to exclude files) under the push or pull_request"                                                                                                    
       [8] "# triggers above. More details at https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushpull_requestpull_request_targetpathspaths-ignore."
       [9] "# For example:"                                                                                                                                                              
      [10] "#     paths:"                                                                                                                                                                
      [11] "#       - 'DESCRIPTION'"                                                                                                                                                     
      [12] "#       - 'NAMESPACE'"                                                                                                                                                       
      [13] "#       - 'R/**'"                                                                                                                                                            
      [14] "#       - 'man/**'"                                                                                                                                                          
      [15] "#       - 'src/**'"                                                                                                                                                          
      [16] "#       - 'tests/**'"                                                                                                                                                        
      [17] "#       - 'inst/**'"                                                                                                                                                         
      [18] "#       - 'data/**'"                                                                                                                                                         
      [19] "#       - 'data-raw/**'"                                                                                                                                                     
      [20] "#       - 'vignettes/**'"                                                                                                                                                    
      [21] "#       - '.github/workflows/call-r-cmd-check.yml'"                                                                                                                          
      [22] ""                                                                                                                                                                            
      [23] "# no permissions are needed by the default github token for this workflow to "                                                                                               
      [24] "# run, so don't pass any."                                                                                                                                                   
      [25] "# https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/controlling-permissions-for-github_token"                                            
      [26] "permissions: {}"                                                                                                                                                             
      [27] ""                                                                                                                                                                            
      [28] "jobs:"                                                                                                                                                                       
      [29] "  call-workflow:"                                                                                                                                                            
      [30] "    uses: nmfs-ost/ghactions4r/.github/workflows/r-cmd-check.yml@v0.3.0"                                                                                                     

---

    Code
      use_version_pin(gha = r_cmd_check_lines, tag = "0.3.0")
    Condition
      Error in `use_version_pin()`:
      ! `tag` must be an existing tag in in ghactions4r
      x You've supplied the `tag` 0.3.0, which is not valid.
      i Available tag options are v1.0.0, v0.3.0, v0.2.0, v0.1.0, v0.1.0-prerel2, and v0.1.0-prerel

