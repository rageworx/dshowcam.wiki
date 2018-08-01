Here is an example code !
```
#include <cstdio>
#include <cstdlib>
#include <cstring>

#include "dshowcam.h"

DShowCamera* dshowcam = NULL;

bool init_camera()
{
    dshowcam = new DShowCamera();
    bool retb = false;

    if ( dshowcam != NULL )
    {
        DShowCamera::DeviceInfos devinfo;
        dshowcam[cx]->EnermateDevice( &devinfo );

        if ( devinfo.size() > 0 )
        {
            wprintf( L"USB Camera Device Information -- \n" );
            wprintf( L" name : %S\n", devinfo[0].name.c_str() );
            wprintf( L" desc.: %S\n", devinfo[0].description.c_str() );
            wprintf( L" path : %S\n", devinfo[0].path.c_str() );
            wprintf( L"\n" );

            devinfo.clear();

            // Let's select first camera.
            dshowcam->SelectDevice( 0 );

            DShowCamera::ConfigItems camcfgs;
            size_t selidx = 0;

            dshowcam->GetConfigs( camcfgs );

            if ( camcfgs.size() > 0 )
            {
                for( size_t cnt=0; cnt<camcfgs.size(); cnt++ )
                {
                    bool   supMed = false;

                    // I need YUYV format !
                    if ( camcfgs[cnt].encodedtype == DShowCamera::YUYV )
                    {
                        supMed = true;
                    }

                    if ( ( selidx >= 0 ) && ( supMed == true ) )
                    {
                        // I need 720p resolution !
                        if ( ( camcfgs[cnt].width == 1280 ) &&
                             ( camcfgs[cnt].height == 720 ) )
                        {
                            selidx = cnt;
                        }
                    }
                }

                camcfgs.clear();

                if ( selidx >= 0 )
                {
                    printf( "Selected camera config ID : %d\n", selidx );
                    dshowcam->SelectConfig( selidx );
                    dshowcam->StartPoll();
                }
                else
                {
                    printf( "No config ID, automaticall set to 0.\n" );
                    dshowcam->SelectConfig( 0 );
                    dshowcam->StartPoll();
                }
                
                DShowCamera::CameraSettingItem setting;

                dshowcam->GetSetting( DShowCamera::EXPOSURE, setting );
                dshowcam->ApplyManualSetting( DShowCamera::EXPOSURE,
                                              setting.default_val - ( setting.val_step * 3 ) );

                dshowcam->GetSetting( DShowCamera::BRIGHTNESS, setting );
                dshowcam->ApplyManualSetting( DShowCamera::BRIGHTNESS,
                                              setting.default_val - ( setting.val_step * 3 ) );
            
                retb = true;
            }
            else
            {
                printf( "No camera configs.\n" );
            }
        }
        else
        {
            printf( "No camera found.\n" );
        }
    }

    return retb;
}

bool captrueaframe()
{
    DShowCamera::CameraConfigItem cfgitem;
    dshowcam->GetCurrentConfig( cfgitem );
    
    unsigned b_w = cfgitem.width;
    unsigned b_h = cfgitem.height;
    
    BYTE* buff = NULL;
    unsigned buffsz = 0;
    
    if ( dshowcam->GrabAFrame( buff, buffsz ) == true )
    {
        if ( ( buff != NULL ) && ( buffsz > 0 ) )
        {
            // Here something you need save RGB array to somewhere ...
            
            delete[] buff;
            buffsz = 0;
            
            return true;
        }
    }
    
    return false;
}


void finalize_camera()
{
    dshowcam->StopPoll();
    delete dshowcam;
}

int main( int argc, char** argv )
{
    if ( init_camera() == true )
    {
        if ( captureaframe() == true )
        {
            printf( "Got a frame !\n");
        }
        
        finalize_camera();
    }
    
    return 0;
}
```