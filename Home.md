`def exec_cmd(cmd, wait=True, timeout=60, shell=True):`
    `child = subprocess.Popen(cmd, shell=shell, stdout=subprocess.PIPE, stderr=subprocess.PIPE)`

    `if wait:`
        `begin_time = time.time()`
        `while True:`
            `ret = child.poll()`
            `if ret is not None:`
                `(stdout, stderr) = child.communicate()`
                `return (ret, stdout, stderr)`
            `else:`
                `use_time = time.time() - begin_time`
                `if use_time > timeout:`
                    `child.terminate()`
                    `return (128, 'timeout to exec cmd', 'timeout to exec cmd')`
                `else:`
                    `time.sleep(0.001)`

    `return (0, "", "")`
