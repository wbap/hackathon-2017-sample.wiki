## Order of the Launch
'Launch Agent' then 'Launch Unity Task'

## First-time Launch (ubuntu, mac)
- Open Terminal
- Go to the git clone directory
- `sh fetch.sh`
- Wait for .caffemodel download & check it.

## Launch Agent
- Open Terminal
- Go to the git clone directory
- `cd agent`
- Check if server.py exists with `ls`
- Launch the agent server with `python server.py`:
- Wait for the following logs:
> INFO loading... {git clone directory}/agent/model/alexnet_feature_extractor.pickle
> INFO done

## Launch Unity Task
- Launch Unity
- Open -> select the environment under the git clone directry
> In case of Mac, press Continue despite the warning "Opening Project in Non-Matching Editor Installation"
- Click StartUp under Assets/Scene
- Press the '▶︎' button at the top of the editor screen

This must lead to the learning!

## Appendix
### Default log output
- {git clone directory}/agent/log

### Setting
- {git clone directory}/agent/config/log.py 

### Types of logs

- access.log: http server access log
- error.log: http server error log
- inbound.log: input for modules of the cognitive architecture
- outbound.log:  output from modules of the cognitive architecture
- application.log: other logs
- task_result.log: numbers of failures & successes to clear tasks
- episode_result.log: steps and time required for episodes to complete

Log files can be viewed with:
`tail -f {file name}`

※task_result.log and episode_result.log can be visualized with tool/plot_result.py.