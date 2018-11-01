#### 整体流程说明
1. 导入的是excel文件,依赖`maatwebsite/excel`库.
2. 在列表页面添加导入按钮
```
        $grid->tools(function ($tools) {
            $tools->append(new ImportButton());
        });
```
3. 创建对应导入任务的处理者,如:
```
class TestImporter implements \Mallto\Admin\Domain\Import\ImportHandlerInterface {


    /**
     * 导入任务处理
     *
     * @param \Mallto\Admin\Data\ImportRecord $importRecord
     * @return mixed
     */
    public function handle($importRecord)
    {
        // TODO: Implement handle() method.
    }

    /**
     * 导入的队列任务执行失败的时候会触发
     *
     * @param  \Mallto\Admin\Data\ImportRecord $record
     * @param null                             $exception
     * @return mixed
     */
    public function fail($record, $exception = null)
    {
        // TODO: Implement fail() method.
    }
}
```


在`http://domain/admin/import_records`模块可以创建任务和查看任务记录,导入任务会创建到import_records表中.

每一个任务都要有处理的导入文件和对应的导入处理者,导入处理者通过依赖注入的方式关联到具体的导入任务,
导入配置上管理`http://domain/admin/import_settings`.

导入配置管理需要配置`模块说明`和`模块标识`,模块标识就是依赖注入的对象标识(`resolve([对象标识])`).

导入文件的时候,需要选择对应的模块及上传文件,选择对应的模块的备选项就是导入配置设置的`模块说明`.

##### 导入处理者示例代码:
```
class MemberCardImport
{
    public function handle($importRecord)
    {
        if (!$importRecord) {
            return;
        }

        $qiniuPrivate = Storage::disk(config("admin.upload.private_disk"));
        $url = $qiniuPrivate->privateDownloadUrl($importRecord->file_url);
        $contents = file_get_contents($url);


//        $tempFileName = 'test.xls';
        $tempFileName = $importRecord->subject_id."_".$importRecord->module_slug."_".$importRecord->created_at.".xls";

        Storage::disk("private")->put($tempFileName, $contents);
        $path = storage_path("private/".$tempFileName);

        $memberLevelNameIds = MemberLevel::where("subject_id", $importRecord->subject_id)
            ->pluck("id", "name");


        //执行两遍,第一遍检查数据是否有错误

        //第二遍,执行导入
        Excel::load($path,
            function (LaravelExcelReader $reader) use ($importRecord, $memberLevelNameIds) {
                $status = "processing";
                $importRecord->status = $status;
                $importRecord->save();

                $reader->chunk("500", function ($results) use ($importRecord, $memberLevelNameIds, &$status) {
                    $importKeys = array_keys($results->first()->toArray());
                    $exceptKeys = ["卡号", "会员等级"];

                    //检查列名是否正确
                    if (array_diff($exceptKeys, $importKeys) || array_diff($importKeys, $exceptKeys)) {
                        $status = "failure";
                        $importRecord->status = $status;
                        $importRecord->failure_reason = "列名错误,请对照导入模板检查";
                        $importRecord->finish_at = TimeUtils::getNowTime();

                        $importRecord->save();

                        return true;
                    } else {
                        foreach ($results as $result) {
                            $result = $result->toArray();
                            $result["subject_id"] = $importRecord->subject_id;
                            $result["member_level_id"] = $memberLevelNameIds[$result["会员等级"]];
                            unset($result["会员等级"]);
                            $result["number"] = $result["卡号"];
                            unset($result["卡号"]);
                            $result['type'] = "physical_card";

                            //检查卡号是否满足规则
                            if (strlen($result["number"]) < 11) {
                                $importRecord->status = "failure";
                                $importRecord->failure_reason = "卡号无效:".$result["number"];
                                $importRecord->finish_at = TimeUtils::getNowTime();
                                $importRecord->save();

                                return true;
                            }


                            //检查是否已经存在该卡号
                            $tempMemberCard = MemberCard::where("subject_id", $importRecord->subject_id)
                                ->where("number", $result["number"])
                                ->first();
                            if ($tempMemberCard) {
                                $status = "failure";
                                $importRecord->status = $status;
                                $importRecord->failure_reason = "卡号已经存在:".$tempMemberCard->number;

                                $importRecord->finish_at = TimeUtils::getNowTime();
                                $importRecord->save();

                                return true;
                            }
                        }
                    }
                }, false); //false 表示导入读数据不使用队列任务,因为这个导入任务本身已经在队列任务中了

                if ($status == "processing") {
                    $reader->chunk("500", function ($results) use ($importRecord, $memberLevelNameIds) {
                        $results = $results->toArray();

                        foreach ($results as $result) {
                            $result["subject_id"] = $importRecord->subject_id;
                            $result["member_level_id"] = $memberLevelNameIds[$result["会员等级"]];
                            unset($result["会员等级"]);
                            $result["number"] = $result["卡号"];
                            unset($result["卡号"]);
                            $result['type'] = "physical_card";

                        }

                        MemberCard::insert($results);

                    }, false);

                    $importRecord->status = "success";
                    $importRecord->save();
                }

            });
    }
}
```