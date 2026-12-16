cmake_minimum_required(VERSION 3.16)

project(povmodeler
    VERSION 1.1.3
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

# Required Dependencies
find_package(OpenGL REQUIRED)
find_package(Freetype REQUIRED)

find_package(Qt6 REQUIRED COMPONENTS
    Core
    Gui
    Widgets
    PrintSupport
    DBus
    Xml
    OpenGLWidgets
)

# Configuration header
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/config-povmodeler.h.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/config-povmodeler.h
)

# Installation directory (defaults to ~/.local/share/povmodeler)
set(POVMODELER_INSTALL_DIR "$ENV{HOME}/.local/share/povmodeler" CACHE PATH "Installation directory")

# Core library sources
set(povmodeler_SRCS
    povmodeleradaptator.cpp
    pmpart.cpp
    pmview.cpp
    pmshell.cpp
    pmobjectdrag.cpp
    pmtreeview.cpp
    pmmessage.cpp
    pmtreeviewitem.cpp
    pmerrordialog.cpp
    pminsertpopup.cpp
    pminserterrordialog.cpp
    pmglview.cpp
    pmrendermanager.cpp
    pmobjectselect.cpp
    pmrendermodesdialog.cpp
    pmpovrayrenderwidget.cpp
    pmpovraywidget.cpp
    pmpovrayoutputwidget.cpp
    pmsettingsdialog.cpp
    pmcolorsettings.cpp
    pmgridsettings.cpp
    pmlayoutsettings.cpp
    pmobjectlibrarysettings.cpp
    pmobjectsettings.cpp
    pmpovraysettings.cpp
    pmpreviewsettings.cpp
    pmopenglsettings.cpp
    pmdockwidget.cpp
    pmdockwidget_private.cpp
    pmviewlayoutmanager.cpp
    pmviewbase.cpp
    pmviewfactory.cpp
    pmunknownview.cpp
    pmdragwidget.cpp
    pmprototypemanager.cpp
    pmobject.cpp
    pmcompositeobject.cpp
    pmgraphicalobject.cpp
    pmsolidobject.cpp
    pmscene.cpp
    pmglobalsettings.cpp
    pmskysphere.cpp
    pmrainbow.cpp
    pmfog.cpp
    pmbox.cpp
    pmsphere.cpp
    pmblob.cpp
    pmblobsphere.cpp
    pmblobcylinder.cpp
    pmtext.cpp
    pmjuliafractal.cpp
    pmcylinder.cpp
    pmcone.cpp
    pmtorus.cpp
    pmplane.cpp
    pmpolynom.cpp
    pmdisc.cpp
    pmbicubicpatch.cpp
    pmtriangle.cpp
    pmlathe.cpp
    pmprism.cpp
    pmsor.cpp
    pmsqe.cpp
    pmheightfield.cpp
    pmheightfieldroam.cpp
    pmcomment.cpp
    pmraw.cpp
    pmnamedobject.cpp
    pmtranslate.cpp
    pmscale.cpp
    pmrotate.cpp
    pmpovraymatrix.cpp
    pmcsg.cpp
    pmcamera.cpp
    pmboundedby.cpp
    pmclippedby.cpp
    pmlight.cpp
    pmlookslike.cpp
    pmprojectedthrough.cpp
    pmtexturebase.cpp
    pmtexture.cpp
    pmpigment.cpp
    pmsolidcolor.cpp
    pmlistpattern.cpp
    pmquickcolor.cpp
    pmpattern.cpp
    pmblendmapmodifiers.cpp
    pmtexturemap.cpp
    pmnormal.cpp
    pmslope.cpp
    pmwarp.cpp
    pmfinish.cpp
    pminterior.cpp
    pmmedia.cpp
    pmmaterial.cpp
    pmmaterialmap.cpp
    pmdensity.cpp
    pmimagemap.cpp
    pmbumpmap.cpp
    pmisosurface.cpp
    pmradiosity.cpp
    pmglobalphotons.cpp
    pmphotons.cpp
    pmlightgroup.cpp
    pminteriortexture.cpp
    pmspheresweep.cpp
    pmmesh.cpp
    pmdetailobject.cpp
    pmdeclare.cpp
    pmobjectlink.cpp
    pmrecursiveobjectiterator.cpp
    pmaddcommand.cpp
    pmcommandmanager.cpp
    pmdatachangecommand.cpp
    pmdeletecommand.cpp
    pmmovecommand.cpp
    pmdialogview.cpp
    pmdialogeditbase.cpp
    pmgraphicalobjectedit.cpp
    pmnamedobjectedit.cpp
    pmsolidobjectedit.cpp
    pmskysphereedit.cpp
    pmglobalsettingsedit.cpp
    pmrainbowedit.cpp
    pmfogedit.cpp
    pmboxedit.cpp
    pmsphereedit.cpp
    pmblobedit.cpp
    pmblobsphereedit.cpp
    pmblobcylinderedit.cpp
    pmtextedit.cpp
    pmjuliafractaledit.cpp
    pmcylinderedit.cpp
    pmconeedit.cpp
    pmtorusedit.cpp
    pmplaneedit.cpp
    pmpolynomedit.cpp
    pmheightfieldedit.cpp
    pmlatheedit.cpp
    pmprismedit.cpp
    pmsoredit.cpp
    pmsqeedit.cpp
    pmdiscedit.cpp
    pmbicubicpatchedit.cpp
    pmtriangleedit.cpp
    pmcommentedit.cpp
    pmrawedit.cpp
    pmrotateedit.cpp
    pmscaleedit.cpp
    pmtranslateedit.cpp
    pmpovraymatrixedit.cpp
    pmcsgedit.cpp
    pmcameraedit.cpp
    pmlightedit.cpp
    pmboundedbyedit.cpp
    pmclippedbyedit.cpp
    pmlineedits.cpp
    pmvectorlistedit.cpp
    pmcoloredit.cpp
    pmlinkedit.cpp
    pmvectoredit.cpp
    pmpalettevalueedit.cpp
    pmformulalabel.cpp
    pmtexturebaseedit.cpp
    pmtextureedit.cpp
    pmpigmentedit.cpp
    pmsolidcoloredit.cpp
    pmlistpatternedit.cpp
    pmquickcoloredit.cpp
    pmpatternedit.cpp
    pmblendmapmodifiersedit.cpp
    pmimagemapedit.cpp
    pmtexturemapedit.cpp
    pmbumpmapedit.cpp
    pmmaterialmapedit.cpp
    pmnormaledit.cpp
    pmslopeedit.cpp
    pmfinishedit.cpp
    pmwarpedit.cpp
    pminterioredit.cpp
    pmmediaedit.cpp
    pmmaterialedit.cpp
    pmdensityedit.cpp
    pmdeclareedit.cpp
    pmobjectlinkedit.cpp
    pmisosurfaceedit.cpp
    pmradiosityedit.cpp
    pmglobalphotonsedit.cpp
    pmphotonsedit.cpp
    pmlightgroupedit.cpp
    pminteriortextureedit.cpp
    pmspheresweepedit.cpp
    pmmeshedit.cpp
    pmdetailobjectedit.cpp
    pmcontrolpoint.cpp
    pm3dcontrolpoint.cpp
    pm2dcontrolpoint.cpp
    pmsorcontrolpoint.cpp
    pmtranslatecontrolpoint.cpp
    pmrotatecontrolpoint.cpp
    pmscalecontrolpoint.cpp
    pmvectorcontrolpoint.cpp
    pmdistancecontrolpoint.cpp
    pmplanenormalcontrolpoint.cpp
    pmmemento.cpp
    pmmapmemento.cpp
    pmsplinememento.cpp
    pmprismmemento.cpp
    pmpalettevaluememento.cpp
    pmiomanager.cpp
    pmpovrayformat.cpp
    pmpovray31format.cpp
    pmpovray35format.cpp
    pmpovray31serialization.cpp
    pmpovray35serialization.cpp
    pmscanner.cpp
    pmparser.cpp
    pmxmlparser.cpp
    pmpovrayparser.cpp
    pmserializer.cpp
    pmoutputdevice.cpp
    pmxmlhelper.cpp
    pmfiledialog.cpp
    pmpalettevalue.cpp
    pmvector.cpp
    pmmath.cpp
    pmmatrix.cpp
    pmviewstructure.cpp
    pmline.cpp
    pmcolor.cpp
    pmpoint.cpp
    pmsymboltable.cpp
    pmactions.cpp
    pmsplinesegment.cpp
    pmsorsegment.cpp
    pmpolynomexponents.cpp
    pmvariant.cpp
    pmmetaobject.cpp
    pmenumproperty.cpp
    pmface.cpp
    pmrendermode.cpp
    pmresourcelocator.cpp
    pmtruetypecache.cpp
    pmdocumentationmap.cpp
    pminsertrulesystem.cpp
    pmlibrarymanager.cpp
    pmlibraryhandle.cpp
    pmlibraryhandleedit.cpp
    pmlibraryobject.cpp
    pmlibraryentrypreview.cpp
    pmlibrarybrowser.cpp
    pmlibraryiconview.cpp
    pmlibraryobjectsearch.cpp
)

# Core static library
add_library(lpovmodeler STATIC ${lpovmodeler_LIB_SRCS})

target_include_directories(lpovmodeler
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
)

target_link_libraries(lpovmodeler
    PUBLIC
        Qt6::Core
        Qt6::Gui
        Qt6::Widgets
        Qt6::PrintSupport
        Qt6::DBus
        Qt6::Xml
        Qt6::OpenGLWidgets
        Qt6::OpenGL
        OpenGL::GL
        OpenGL::GLU
        Freetype::Freetype
)

#file(GLOB povmodeler_HDRS "*.h")

set(povmodeler_HDRS "")
foreach(src ${povmodeler_SRCS})
    string(REGEX REPLACE "\\.cpp$" ".h" hdr "${src}")
    if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/${hdr}")
        list(APPEND povmodeler_HDRS "${hdr}")
    endif()
endforeach()

# Aggiungi qui eventuali .h extra che non hanno un .cpp corrispondente
list(APPEND povmodeler_HDRS
    config-povmodeler.h
    version.h
)

add_executable(povmodeler
    main.cpp
    add-png-icons.qrc
    ${povmodeler_SRCS}
    ${povmodeler_HDRS}
)

#add_executable(povmodeler
#    main.cpp
#    add-png-icons.qrc
#    ${povmodeler_SRCS}
#)

target_include_directories(povmodeler
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
        ${CMAKE_CURRENT_BINARY_DIR}
)

target_link_libraries(povmodeler
    PRIVATE
        Qt6::Core
        Qt6::Gui
        Qt6::Widgets
        Qt6::PrintSupport
        Qt6::DBus
        Qt6::Xml
        Qt6::OpenGLWidgets
        Qt6::OpenGL
        OpenGL::GL
        OpenGL::GLU
        Freetype::Freetype
)

install(FILES
    povraydocmap.xml
    baseinsertrules.xml
    questionmark.png
    org.povmodeler.xml
    DESTINATION ${POVMODELER_INSTALL_DIR}
)

install(DIRECTORY examples/
    DESTINATION ${POVMODELER_INSTALL_DIR}/examples
)

install(DIRECTORY library/
    DESTINATION ${POVMODELER_INSTALL_DIR}/library
)
